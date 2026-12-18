# Module 11 — Ansible for Production Support and Operational Automation

Deploy a versioned service configuration through a reusable role. Preview and verify the changes, protect a sample secret with Vault, and repair a deliberately drifted file. This module has its own directory and can run on the controller or on a target provisioned by Terraform.

## Prepare the control node and inventory

Run shell blocks as your normal user on the existing **Ubuntu Server 24.04 LTS x86-64 EC2 lab controller**. Use Bash. The controller can double as a standalone managed node by using `ansible_connection=local`. The SSH path uses the Ubuntu EC2 target from Module 9 or another designated Ubuntu 24.04 lab VM with Python 3, SSH and sudo access. Use only one inventory path. Package installation needs outbound access to approved mirrors.

### Install Ansible Core

~~~bash
sudo apt-get update
sudo apt-get install -y pipx openssh-client curl python3
pipx install 'ansible-core==2.20.*'
export PATH="$HOME/.local/bin:$PATH"
ansible --version
python3 --version
~~~

`pipx` creates an isolated environment for the CLI. Core 2.20 supports control-node Python 3.12 and Ubuntu 24.04 provides Python 3.12. Record the patch version printed by `ansible --version`. If the requested version is already installed, the installer reports it. Run the `export PATH` line again in a new shell when needed. [Ansible installation](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html) · [Core support matrix](https://docs.ansible.com/projects/ansible/latest/reference_appendices/release_and_maintenance.html)

~~~bash
mkdir -p "$HOME/sre-labs/ansible/module11"
cd "$HOME/sre-labs/ansible/module11"
cat > ansible.cfg <<'EOF'
[defaults]
inventory = ./inventory.ini
host_key_checking = True
EOF
~~~

Choose **one** inventory.

- **Standalone:** Run the first block to configure the controller locally.
- **Terraform handoff:** Run the second block if Module 9's Ubuntu target is still running. Verify the SSH fingerprint using Module 10's SSH steps before accepting it. If your key has a passphrase, load the Module 9 key with `ssh-add` into an active agent, as shown in Module 10. To reuse a different working Module 10 target, use `cp "$HOME/sre-labs/ansible/module10/inventory.ini" ./inventory.ini` instead.

~~~bash
cat > inventory.ini <<'EOF'
[web]
lab-local ansible_connection=local ansible_python_interpreter=/usr/bin/python3
EOF
~~~

~~~bash
TARGET_IP=$(terraform -chdir="$HOME/sre-labs/terraform/module9" output -raw private_ip)
ssh -i "$HOME/.ssh/sre-m9-ed25519" "ubuntu@$TARGET_IP" 'hostname; python3 --version; sudo -n true'
cat > inventory.ini <<EOF
[web]
lab-ec2 ansible_host=$TARGET_IP ansible_user=ubuntu ansible_ssh_private_key_file=$HOME/.ssh/sre-m9-ed25519 ansible_python_interpreter=/usr/bin/python3
EOF
~~~

~~~bash
ansible-inventory --graph
ansible web -m ansible.builtin.ping
ansible web -m ansible.builtin.command -a 'ss -ltn sport = :18081'
~~~

`terraform -chdir` reads the deployment’s output from another directory. `--graph` shows selected groups, `-m` selects a module and `-a` passes arguments. `ss -ltn` shows listening TCP ports numerically. Confirm `pong` and that no unrelated process uses 18081. This is the Terraform/Ansible boundary. Terraform owns the VM and infrastructure identity. Ansible manages software and configuration over the verified connection. In production, use two separately reviewed stages and hand off only the instance identifiers or addresses needed to build inventory. Most labs use one managed host. If two approved Ubuntu hosts are available, add a second inventory line with its own alias, address and key, verify both with `ping`, and `serial: 1` will configure them one at a time.

## 1. Build the role and environment settings

In production, use one tested role that can render different settings per group. Role defaults are shared. Inventory group variables override them. Facts provide OS information. Jinja2 templates render values and can use conditions and loops. This small service illustrates a configuration pattern shared with larger applications. It runs with a dedicated account and listens on loopback.

~~~bash
mkdir -p roles/inventory_service/{defaults,tasks,handlers,templates} group_vars

cat > roles/inventory_service/defaults/main.yml <<'EOF'
---
service_user: sre-m11
service_name: sre-ansible-m11
web_port: 18081
web_root: /var/lib/sre-ansible-m11
release_name: inventory-stable
inventory_items:
  - adapter
  - cable
EOF

cat > group_vars/web.yml <<'EOF'
---
release_name: inventory-staging
inventory_items:
  - adapter
  - cable
  - docking station
EOF

cat > roles/inventory_service/templates/index.html.j2 <<'EOF'
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Inventory</title></head>
<body>
  <h1>{{ release_name }}</h1>
  <p>Host: {{ inventory_hostname | e }} ({{ ansible_facts['distribution'] | e }})</p>
  {% if inventory_items %}
  <ul>
  {% for item in inventory_items %}
    <li>{{ item | e }}</li>
  {% endfor %}
  </ul>
  {% else %}
  <p>No items configured.</p>
  {% endif %}
</body>
</html>
EOF

cat > roles/inventory_service/templates/service.j2 <<'EOF'
[Unit]
Description=Ansible Module 11 inventory service
After=network.target

[Service]
User={{ service_user }}
ExecStart=/usr/bin/python3 -m http.server {{ web_port }} --bind 127.0.0.1 --directory {{ web_root }}
Restart=on-failure
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
EOF
~~~

`mkdir -p` makes the full role structure. Brace expansion creates sibling directories. `{{ … }}` interpolates values, `{% … %}` controls template output and `| e` HTML-escapes data. The systemd service account has no login and the document root is deploy-managed. [Templates](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/template_module.html) · [Variable precedence](https://docs.ansible.com/projects/ansible/latest/reference_appendices/general_precedence.html)

## 2. Automate packages, ownership, configuration and service

~~~bash
cat > roles/inventory_service/tasks/main.yml <<'EOF'
---
- name: Ensure this is a supported lab host
  ansible.builtin.assert:
    that:
      - ansible_facts['distribution'] == 'Ubuntu'
      - ansible_facts['distribution_version'] == '24.04'
  tags: [always]

- name: Ensure package and dedicated service account exist
  tags: [setup]
  block:
    - name: Install the runtime on Ubuntu
      ansible.builtin.apt:
        name: python3
        state: present
        update_cache: true
        cache_valid_time: 3600
      when: ansible_facts['os_family'] == 'Debian'
    - name: Create the non-login account
      ansible.builtin.user:
        name: "{{ service_user }}"
        system: true
        create_home: false
        shell: /usr/sbin/nologin

- name: Manage rendered service configuration and files
  tags: [config]
  block:
    - name: Create service directories
      ansible.builtin.file:
        path: "{{ item }}"
        state: directory
        owner: root
        group: root
        mode: "0755"
      loop:
        - "{{ web_root }}"
        - "{{ web_root }}/assets"
    - name: Deploy the inventory page
      ansible.builtin.template:
        src: index.html.j2
        dest: "{{ web_root }}/index.html"
        owner: root
        group: root
        mode: "0644"
    - name: Install the systemd service definition
      ansible.builtin.template:
        src: service.j2
        dest: "/etc/systemd/system/{{ service_name }}.service"
        owner: root
        group: root
        mode: "0644"
      notify: Reload and restart inventory service
    - name: Run any pending handler
      ansible.builtin.meta: flush_handlers
    - name: Enable and start inventory
      ansible.builtin.systemd_service:
        name: "{{ service_name }}"
        state: started
        enabled: true

- name: Verify endpoint and collect diagnostics on failure
  when: not ansible_check_mode
  tags: [verify]
  block:
    - name: Wait for the expected release over HTTP
      ansible.builtin.uri:
        url: "http://127.0.0.1:{{ web_port }}/"
        return_content: true
        status_code: 200
      register: release_response
      until: (release_response.status | default(0)) == 200 and release_name in (release_response.content | default(''))
      retries: 5
      delay: 2
  rescue:
    - name: Print recent lab service logs
      ansible.builtin.command:
        argv:
          - journalctl
          - -u
          - "{{ service_name }}"
          - -n
          - "15"
          - --no-pager
      register: lab_journal
      changed_when: false
    - name: Stop the deployment with the captured evidence
      ansible.builtin.fail:
        msg: "Inventory verification failed. Recent service log: {{ lab_journal.stdout }}"
EOF

cat > roles/inventory_service/handlers/main.yml <<'EOF'
---
- name: Reload and restart inventory service
  ansible.builtin.systemd_service:
    name: "{{ service_name }}"
    state: restarted
    daemon_reload: true
EOF

cat > site.yml <<'EOF'
---
- name: Deploy the inventory service
  hosts: web
  become: true
  serial: 1
  roles:
    - inventory_service
EOF

ansible-playbook --syntax-check site.yml
ansible-playbook --list-tags site.yml
ansible-playbook --limit web site.yml
ansible-playbook --limit web site.yml
~~~

`loop` runs one module for each directory and `item` is the current entry. `when` controls execution by facts or mode. `register` stores results and `until` with `retries` and `delay` retries a bounded health check. `rescue` collects evidence and `fail` keeps a bad release visible in the job outcome. `journalctl -u` filters by service, `-n 15` selects the most recent 15 entries, and `--no-pager` returns output directly. `changed_when: false` marks evidence collection as read-only. `serial: 1` limits this play to one host at a time. Expect HTTP success and a second application with no new changes while the package cache is fresh. Add `-K` for a sudo password if required. [Loops](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_loops.html) · [Error handling](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_error_handling.html)

## 3. Preview a change before applying it

Update `release_name` from `inventory-staging` to `inventory-2026-demo` in `group_vars/web.yml`. Use the initialized service for this dry run. A first-ever check-mode run can fail on tasks whose prerequisites only an actual apply creates.

~~~bash
nano group_vars/web.yml
ansible-playbook --limit web --tags config --check --diff site.yml
ansible-playbook --limit web --tags config,verify site.yml
ansible-playbook --limit web --tags verify site.yml
~~~

`--tags` selects task groups. `--check` requests predicted results for supported modules. `--diff` shows before and after content. Verify that the predicted change is limited to the lab page, then apply and confirm the health check. Tasks may behave differently in check mode and secret-rendering tasks should use `no_log: true` and `diff: false`. This demo’s HTTP verification deliberately skips check mode. [Check and diff mode](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html)

## 4. Practice Ansible Vault safely

Vault protects values in files at rest. The controller decrypts them for use at runtime. Use only pretend data and keep the password separate. In a pipeline store the unlock credential in the approved CI secret store and avoid displaying values through debug tasks or diffs.

~~~bash
umask 077
ansible-vault create --editor nano demo-vault.yml
~~~

When Nano opens, enter just the following YAML. Save with **Ctrl+O**, **Enter**, **Ctrl+X**.

~~~yaml
---
vault_demo_token: "training-example-only"
~~~

~~~bash
cat > verify-vault.yml <<'EOF'
---
- name: Verify Vault can load a protected lab variable
  hosts: localhost
  connection: local
  gather_facts: false
  vars_files:
    - demo-vault.yml
  tasks:
    - name: Confirm the practice value is available
      ansible.builtin.assert:
        that:
          - vault_demo_token | length > 0
      no_log: true
EOF

head -n 1 demo-vault.yml
ansible-playbook --ask-vault-pass verify-vault.yml
~~~

`head -n 1` displays the first line, which should begin with `$ANSIBLE_VAULT`. `--ask-vault-pass` requests the unlock password interactively. `no_log` suppresses task details. Expect a successful play with the sensitive result censored. [Ansible Vault](https://docs.ansible.com/projects/ansible/latest/vault_guide/index.html)

## 5. Git and CI review

Keep role files, templates and environment example variables in version control. CI checks the code on a hosted runner without target credentials. A separate protected deployment job should use private network access, an approved inventory and per-environment credentials.

~~~bash
sudo apt-get install -y git
cat > .gitignore <<'EOF'
inventory.ini
demo-vault.yml
*.pem
*.retry
EOF

git init -b main
git add .gitignore ansible.cfg group_vars roles site.yml verify-vault.yml
git diff --cached --stat
ansible-playbook --syntax-check site.yml
~~~

`git init -b main` creates a local Git repo with the initial branch named main. `git add` stages the named files. `git diff --cached --stat` shows the staged changes by file. Review that the real inventory and practice Vault file are absent. Use the GitHub Actions example below if creating a source repo for this exercise. Create the workflow directory with `mkdir -p .github/workflows` and save the file as `.github/workflows/ansible-check.yml`. The job writes a local inventory fixture during validation.

~~~yaml
name: Ansible validation
on:
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  syntax:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - name: Check syntax without lab credentials
        run: |
          pipx install 'ansible-core==2.20.*'
          printf '[web]\nlocalhost ansible_connection=local\n' > inventory.ini
          "$HOME/.local/bin/ansible-playbook" --syntax-check site.yml
~~~

This check-only job verifies syntax and role loading. It connects to no EC2 hosts. In a deployment pipeline, pass Terraform outputs through an authorized handoff, run Ansible against the resulting inventory with `--limit`, require review for protected environments, and record the end-to-end health checks. Maintain the existing hosts with Ansible until you explicitly destroy the infrastructure with Terraform.

## 6. End-to-end demo — repair a drifted inventory page

Run the baseline verification first. Override only the lab page, reproduce the failed expected-release check, and use the role to recover.

~~~bash
ansible-playbook --limit web --tags verify site.yml
ansible web -b -m ansible.builtin.copy \
  -a 'dest=/var/lib/sre-ansible-m11/index.html content=manual-drift mode=0644'
ansible-playbook --limit web --tags verify site.yml
ansible-playbook --limit web --tags config --check --diff site.yml
ansible-playbook --limit web --tags config,verify site.yml
~~~

A raw HTTP 200 may persist after the content was changed. The role verifies both status and the expected release label. The first post-drift check should fail with recent logs after retries. The diff shows the changed page. The repair restores the template and passes HTTP verification.

## Cleanup

Run the following against the same Module 11 inventory. It removes only the demo's processes, unit, content and service account.

~~~bash
ansible web -b -m ansible.builtin.systemd_service -a 'name=sre-ansible-m11 state=stopped enabled=false'
ansible web -b -m ansible.builtin.file -a 'path=/etc/systemd/system/sre-ansible-m11.service state=absent'
ansible web -b -m ansible.builtin.systemd_service -a 'daemon_reload=true'
ansible web -b -m ansible.builtin.file -a 'path=/var/lib/sre-ansible-m11 state=absent'
ansible web -b -m ansible.builtin.user -a 'name=sre-m11 state=absent'
ansible web -m ansible.builtin.command -a 'ss -ltn sport = :18081'
~~~

Confirm no remaining listener. If you used the Module 9 host, use its Terraform cleanup block after this verification. Keep the original course controller and its packages.

## Verification

Embedded YAML files and the GitHub Actions example were parsed. The role, Vault and recovery exercises require the Ubuntu lab environment. The official references were opened on 18 December 2026.
