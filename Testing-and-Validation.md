### **Testing and Validation**

[Back to Home](https://github.com/hafizhfadh/postansible/wiki)

1. **Test Patroni Cluster Health**:
   Run `scripts/test_patroni.sh` to check Patroni cluster status:
   ```bash
   bash scripts/test_patroni.sh
   ```

2. **Validate Pgpool-II**:
   Run `scripts/test_pgpool.sh` to confirm Pgpool-II connectivity:
   ```bash
   bash scripts/test_pgpool.sh
   ```

3. **Simulate Failover**:
   Run `scripts/test_failover.sh` to test failover functionality:
   ```bash
   bash scripts/test_failover.sh
   ```