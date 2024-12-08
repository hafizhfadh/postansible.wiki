### **Troubleshooting**

[Back to Home](https://github.com/hafizhfadh/postansible/wiki)

#### Common Issues

1. **Connection Timeout**:
   - Verify SSH connectivity to nodes.
   - Ensure `pg_hba.conf` allows connections from Pgpool-II.

2. **Service Fails to Start**:
   - Check service logs:
     ```bash
     journalctl -u patroni
     journalctl -u pgpool2
     ```

3. **Cluster State Issues**:
   - Use Patroni REST API for debugging:
     ```bash
     curl http://<node_ip>:8008/cluster
     ```