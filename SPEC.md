# github action workflows

## 1.x-rhel8

### Workflow Inputs
- `tag`: Git tag to checkout from https://github.com/aws/efs-utils (required, example: `v1.36.0`)

### Container
- Base image: Rocky Linux 8

### Build Steps

1. **Checkout Tag**
   - Clone https://github.com/aws/efs-utils
   - Checkout the specified tag

2. **Install Dependencies**
   ```bash
   sudo yum -y install git rpm-build make rust cargo openssl-devel gcc gcc-c++ cmake wget perl
   ```

3. **Build RPM**
   ```bash
   make rpm
   ```
   - Generated RPM will be in `build/amazon-efs-utils*.rpm`

4. **Publish Artifact**
   - Upload the generated RPM file(s) from `build/` directory as GitHub release assets
   - Associate with the workflow run as artifacts

### Requirements
- Minimum 2 vCPUs and 4GB RAM
- GCC version 13 or earlier (if using GCC 14+, may need to downgrade)

