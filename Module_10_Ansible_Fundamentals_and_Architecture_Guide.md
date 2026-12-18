# Module 10 — Ansible Fundamentals and Architecture

Connect to a managed host, run small operations, and deploy a loopback-only demo service through a playbook. Use Module 9's EC2 output for SSH practice or the standalone local inventory.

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
mkdir -p "$HOME/sre-labs/ansible/module10"
cd "$HOME/sre-labs/ansible/module10"
cat > ansible.cfg <<'EOF'
[defaults]
inventory = ./inventory.ini
host_key_checking = True
EOF
~~~

`ansible.cfg` supplies project defaults. Keep the directory user-owned. `host_key_checking` verifies an SSH server’s identity and helps catch a changed host after reprovisioning. [Ansible configuration](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html)

## 1. Configuration management, architecture and inventory

The **control node** runs Ansible. A **managed node** receives tasks over SSH and normally runs supported Python. No Ansible agent is installed on the managed node. Configuration management makes installed packages, files and running services converge on the declared state. For example, use the same playbook to repair a drifted monitoring agent across Ubuntu instances. Inventory groups hosts by purpose, such as `web`. Static inventories are explicit lists. A dynamic inventory plugin queries an authoritative source at runtime, such as AWS. The next module builds an inventory from real Terraform output without an AWS inventory plugin.

**Standalone inventory.** Run on the control EC2 to practice without a second instance:

~~~bash
cat > inventory.ini <<'EOF'
[web]
lab-local ansible_connection=local ansible_python_interpreter=/usr/bin/python3
EOF
~~~

**SSH inventory.** Run on the controller instead if Module 9's instance is running:

~~~bash
TARGET_IP=$(terraform -chdir="$HOME/sre-labs/terraform/module9" output -raw private_ip)
ssh -i "$HOME/.ssh/sre-m9-ed25519" "ubuntu@$TARGET_IP" 'hostname; python3 --version; sudo -n true'
cat > inventory.ini <<EOF
[web]
lab-ec2 ansible_host=$TARGET_IP ansible_user=ubuntu ansible_ssh_private_key_file=$HOME/.ssh/sre-m9-ed25519 ansible_python_interpreter=/usr/bin/python3
EOF
~~~

`terraform -chdir=…` runs in Module 9 while leaving the controller shell in Module 10. `ssh -i` selects the private key. `sudo -n true` tests passwordless sudo without prompting. When SSH shows a first-connection fingerprint, compare it with a trusted administrator source, such as the target’s EC2 system log under **Actions → Monitor and troubleshoot → Get system log** if cloud-init published it there. Accept only after comparison. This records the key in `known_hosts`. For another approved target, set `TARGET_IP` to its private address and substitute the corresponding login/key in both commands. If the key is passphrase-protected, load it before Ansible starts:

~~~bash
eval "$(ssh-agent -s)"
ssh-add "$HOME/.ssh/sre-m9-ed25519"
~~~

`ssh-agent -s` prints shell settings for the agent socket and `eval` loads them into this shell. `ssh-add` unlocks the named key into the agent for later tasks. Mark the working directory and inspect both the configuration and group.

~~~bash
ansible-config dump --only-changed
ansible-inventory --graph
ansible web -m ansible.builtin.ping
~~~

`--only-changed` shows active non-default configuration. `--graph` shows inventory groups and hosts. `web` is the host pattern, `-m` selects a module. `ansible.builtin.ping` validates the transport and Python, and returns `pong`. It does not send ICMP traffic. [Inventory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html) · [Ansible ping](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/ping_module.html)

## 2. Ad-hoc commands, modules, facts and privilege escalation

Use ad-hoc commands for one-off evidence and a playbook for repeatable changes. Facts describe a host. `become` is task privilege escalation, commonly via sudo to root. Test the command without and with escalation to see the effective identity.

~~~bash
ansible web -m ansible.builtin.command -a 'id -un'
ansible web -m ansible.builtin.command -a 'id -un' -b
ansible web -m ansible.builtin.setup -a 'filter=ansible_distribution*'
ansible web -m ansible.builtin.command -a 'df -h /'
~~~

`-a` supplies module arguments. `-b` enables privilege escalation. `id -un` prints the effective username. `setup` collects facts, with `filter` selecting keys. `df -h /` reports root filesystem usage in human-readable sizes. If sudo prompts on the lab VM, add `-K` to commands and playbooks that escalate. [Ad-hoc commands](https://docs.ansible.com/projects/ansible/latest/command_guide/intro_adhoc.html) · [Become](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_privilege_escalation.html)

## 3. Playbook, tasks, variables and handlers

A playbook is a YAML list of plays. A play selects hosts and runs ordered tasks. Indent with spaces. Modules implement desired state, such as a package being present or a service being started. A handler is notified when a task reports a change. This distinction prevents unnecessary restarts during repeat runs. Use a course-specific loopback service to avoid taking over an existing web port. Check that port 18080 is free before applying.

~~~bash
ansible web -m ansible.builtin.command -a 'ss -ltn sport = :18080'

cat > site.yml <<'EOF'
---
- name: Run a lab web service on loopback
  hosts: web
  become: true
  vars:
    web_port: 18080
    web_root: /var/lib/sre-ansible-m10
    service_name: sre-ansible-m10
  tasks:
    - name: Ensure Python is installed
      ansible.builtin.apt:
        name: python3
        state: present
        update_cache: true
        cache_valid_time: 3600
    - name: Create the document root
      ansible.builtin.file:
        path: "{{ web_root }}"
        state: directory
        owner: root
        group: root
        mode: "0755"
    - name: Write the default page
      ansible.builtin.copy:
        content: "Inventory lab is healthy on {{ ansible_facts['distribution'] }}.\n"
        dest: "{{ web_root }}/index.html"
        mode: "0644"
    - name: Install the systemd unit
      ansible.builtin.copy:
        dest: "/etc/systemd/system/{{ service_name }}.service"
        mode: "0644"
        content: |
          [Unit]
          Description=Ansible Module 10 lab web service
          After=network.target

          [Service]
          User=nobody
          ExecStart=/usr/bin/python3 -m http.server {{ web_port }} --bind 127.0.0.1 --directory {{ web_root }}
          Restart=on-failure

          [Install]
          WantedBy=multi-user.target
      notify: Reload and restart the lab web service
    - name: Run a pending handler before checking the service
      ansible.builtin.meta: flush_handlers
    - name: Ensure lab service is enabled and running
      ansible.builtin.systemd_service:
        name: "{{ service_name }}"
        enabled: true
        state: started
    - name: Verify the loopback HTTP endpoint
      ansible.builtin.uri:
        url: "http://127.0.0.1:{{ web_port }}/"
        status_code: 200
  handlers:
    - name: Reload and restart the lab web service
      ansible.builtin.systemd_service:
        name: "{{ service_name }}"
        daemon_reload: true
        state: restarted
EOF

ansible-playbook --syntax-check site.yml
ansible-playbook --list-hosts site.yml
ansible-playbook --limit web site.yml
ansible-playbook --limit web site.yml
~~~

`ss -ltn` lists listening TCP sockets using numeric ports. No matching listening line should appear. `--syntax-check` parses the playbook without changing a host. `--list-hosts` resolves the selected inventory targets. `--limit web` narrows execution. `daemon_reload` rereads systemd unit files and `enabled` makes the service start at boot. The first run changes the files and starts the service. The second run should skip the handler and show zero changes while the package cache is still fresh. The HTTP module executes on the managed node and reaches that node's loopback without opening a security group port. This Python service is a small lab fixture. [Playbooks](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html) · [Handlers](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_handlers.html)

## 4. Try a role and execution options

A role groups related automation into a reusable structure. Roles help teams use the same preflight across playbooks. Here the separate role asserts the lab OS before any service operation.

~~~bash
mkdir -p roles/preflight/tasks
cat > roles/preflight/tasks/main.yml <<'EOF'
---
- name: Check that this target is Ubuntu 24.04
  ansible.builtin.assert:
    that:
      - ansible_facts['distribution'] == 'Ubuntu'
      - ansible_facts['distribution_version'] == '24.04'
EOF

cat > verify.yml <<'EOF'
---
- name: Preflight the designated web group
  hosts: web
  roles:
    - preflight
EOF

ansible-playbook --list-tasks verify.yml
ansible-playbook -v --limit web verify.yml
~~~

`--list-tasks` shows task names without running them. `-v` increases verbosity and `assert` fails with explicit evidence when the environment differs. The expected result is a passing assertion for your Ubuntu 24.04 target. [Roles](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html)

## 5. End-to-end demo — recover a stopped service

Simulate manual drift in the lab service, capture evidence, and converge back to the desired state. The service and fixture from Section 3 are the baseline.

~~~bash
ansible web -b -m ansible.builtin.systemd_service -a 'name=sre-ansible-m10 state=stopped'
ansible web -m ansible.builtin.command -a 'systemctl is-active sre-ansible-m10'
ansible-playbook --limit web site.yml
ansible web -m ansible.builtin.uri -a 'url=http://127.0.0.1:18080/ status_code=200'
~~~

`systemctl is-active` exits nonzero and prints `inactive` in the simulated failure. The playbook starts the service because desired state requires `started`. The handler skips if the unit content did not change. Last, confirm the HTTP module returns status 200.

## Cleanup

Remove your demo files and service. Keep the host and inventory if using Module 11. The `file` module removes the named directory and its generated page.

~~~bash
ansible web -b -m ansible.builtin.systemd_service -a 'name=sre-ansible-m10 state=stopped enabled=false'
ansible web -b -m ansible.builtin.file -a 'path=/etc/systemd/system/sre-ansible-m10.service state=absent'
ansible web -b -m ansible.builtin.systemd_service -a 'daemon_reload=true'
ansible web -b -m ansible.builtin.file -a 'path=/var/lib/sre-ansible-m10 state=absent'
ansible web -m ansible.builtin.command -a 'ss -ltn sport = :18080'
~~~

Expect no matching listener. Add `-K` for sudo prompts where needed. Keep the default Python package. If an SSH agent was started just for the lab, `ssh-agent -k` shuts down the agent associated with that shell after you finish Module 11.

## Verification

The embedded playbook and role files were parsed as YAML. SSH, Ansible task execution and service recovery require the Ubuntu lab hosts. The official references were opened on 18 December 2026.
