#### Repository Structure

```
postansible/
├── Dockerfile               # Dockerfile for setting up the Ansible environment
├── run.sh                   # Main script for deployment and testing
├── ansible/
│   ├── inventory/           # Inventory files
│   │   └── production.yml   # Inventory for production
│   ├── playbooks/           # Ansible playbooks
│   │   └── setup_postgresql.yml  # Main playbook for setup
│   │   └── templates/       # Templates for configuration files
├── scripts/                 # Testing scripts
├── secrets/                 # Encrypted credentials and vault password
├── logs/                    # Log storage
├── .env                     # Environment variables
└── README.md                # Project documentation
```
