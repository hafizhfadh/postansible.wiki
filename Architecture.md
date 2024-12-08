### **Architecture**

[Back to Home](https://github.com/hafizhfadh/postansible/wiki)

#### High-Level Architecture

The project deploys the following components:

1. **Percona PostgreSQL**:
   - Provides database services with advanced monitoring and performance tools.
   - Includes extensions like `pg_stat_monitor` and `pg_repack`.

2. **Patroni**:
   - Manages high availability with automatic failover.

3. **Pgpool-II**:
   - Balances client queries across nodes for better performance.

4. **Etcd**:
   - Handles distributed consensus for Patroni.
