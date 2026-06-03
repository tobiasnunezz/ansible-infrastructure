# Ansible Infrastructure Automation

Infrastructure-as-Code playbooks for automated deployment of monitoring agents across Linux servers.

## Structure

```
├── inventory/
│   └── hosts.yml          # Dynamic inventory
├── playbooks/
│   ├── deploy-agents.yml  # Main deployment playbook
│   └── update-config.yml  # Configuration updates
└── roles/
    └── monitoring-agent/  # Reusable role
        ├── tasks/         # Installation & configuration
        ├── handlers/      # Service management
        ├── templates/     # Config file templates
        └── vars/          # OS-specific variables
```

## Features

- Multi-OS support (EL7/EL9/Ubuntu)
- Offline/air-gapped installation
- Idempotent execution
- Dynamic service discovery
- Zero pre-installed deps (agentless)
```
