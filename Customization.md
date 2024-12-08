### **Customization**

[Back to Home](https://github.com/hafizhfadh/postansible/wiki)

1. **Customize PostgreSQL Parameters**:
   Edit `ansible/playbooks/templates/patroni.yml.j2` to modify `postgresql.conf` settings:
   ```yaml
   postgresql:
     parameters:
       max_connections: 200
       shared_buffers: 256MB
   ```

2. **Add Extensions**:
   Enable additional Percona PostgreSQL extensions via:
   ```bash
   psql -U postgres -c "CREATE EXTENSION pg_stat_statements;"
   ```