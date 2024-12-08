### **Deployment Guide**

[Back to Home](https://github.com/hafizhfadh/postansible/wiki)

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/hafizhfadh/postansible.git
   cd postansible
   ```

2. **Build the Docker Image**:
   ```bash
   docker build -t postansible-setup .
   ```

3. **Update Inventory**:
   Edit `ansible/inventory/production.yml` to match your nodes' IPs and SSH credentials.

4. **Run Deployment**:
   Execute the main script:
   ```bash
   docker run --rm -it \
     -v ~/.ssh:/root/.ssh \
     -v $(pwd):/workspace \
     postansible-setup \
     bash run.sh
   ```