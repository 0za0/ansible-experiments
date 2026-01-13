# ansible-experiments

This repo contains a few example Ansible roles/playbooks for managing mostly-RHEL fleets.

## Inventory
Edit `inventory/hosts.ini` to match your environment.

## 1) Gather + export host metadata
Runs fact gathering, checks for “well-known apps” (apache/jboss/etc), and exports a per-host YAML file.

Run:
- `ansible-playbook playbooks/gather_metadata.yml`

Output:
- `inventory/host_vars/<host>/discovered.yml`
- `artifacts/host_metadata/<host>.yml`

### Constructed inventory example
After running the metadata playbook at least once, you can build groups dynamically from `discovered.*`:
- `ansible-inventory -i inventory/hosts.ini -i inventory/constructed.yml --graph`

## 2) Install Apache (httpd) from a config file
Provide a YAML config file (extension doesn’t matter — `.config` is fine).

If you want the playbook to target the dynamically-created `apache` group, run it with both inventory sources:
- `ansible-playbook -i inventory/hosts.ini -i inventory/constructed.yml playbooks/install_apache.yml -e rhel_apache_config_file=examples/apache/httpd.config.yml`

(Alternatively, define a static `[apache]` group in `inventory/hosts.ini` and run without `inventory/constructed.yml`.)

## 3) Generate an error report
Collects a few common diagnostics (disk/inode usage, httpd logs if present) and generates a per-host report file.

Run:
- `ansible-playbook playbooks/generate_error_log.yml`

Output:
- `artifacts/error_reports/<host>-<timestamp>.txt`

## Notes
- These roles intentionally use only built-in modules + basic shell/command calls, so they’re easy to run in minimal Ansible installs.
- Anything environment-specific (users, TLS cert paths, etc.) should be provided via inventory vars and/or Ansible Vault.
