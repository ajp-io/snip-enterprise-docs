# Embedded Cluster Installation

Install Snip Enterprise on a bare VM — no existing Kubernetes required. This uses Replicated Embedded Cluster v3, which provisions a single-node k0s cluster automatically.

## Prerequisites

- Ubuntu 22.04 VM (minimum 4 CPU / 8 GB RAM / 40 GB disk)
- Ports 30080 (admin console) and 30081 (app) accessible
- Your license file — download it from this portal
- Root access on the VM

## 1. Download the installer

On your VM, run:

```bash
curl -fL -u "<your-license-id>:<your-license-id>" \
  https://replicated.app/embedded/snip-enterprise/stable \
  -o snip-enterprise.tgz
tar xzf snip-enterprise.tgz
```

Replace `<your-license-id>` with your license ID (shown in this portal).

## 2. Download your license

From this portal, download your license file and transfer it to the VM (e.g. `~/license.yaml`).

## 3. Create a config values file

Create `~/config-values.yaml` on the VM:

```yaml
apiVersion: kots.io/v1beta1
kind: ConfigValues
metadata:
  name: snip-enterprise
spec:
  values:
    base_url:
      value: "http://<vm-ip-or-hostname>:30081"
    db_type:
      value: embedded
    redis_type:
      value: embedded
    analytics_enabled:
      value: "1"
    link_expiry_default_ttl:
      value: "30"
```

Replace `<vm-ip-or-hostname>` with the IP or hostname where the VM is accessible.

## 4. Run the installer

```bash
sudo ./snip-enterprise install \
  --license ~/license.yaml \
  --config-values ~/config-values.yaml \
  --headless \
  --installer-password <choose-a-password> \
  --yes
```

The install takes 5–10 minutes. When complete you'll see a success message.

## 5. Verify

```bash
sudo k0s kubectl get pods -A
```

All pods should show `Running` or `Completed`.

## 6. Access the app

Open `http://<vm-ip-or-hostname>:30081` in your browser.

The admin console is at `https://<vm-ip-or-hostname>:30080` (use the installer password you set).

> **Important:** The `base_url` you set in `config-values.yaml` must match the address customers use to reach the app. Short-link redirects will fail if these differ.

## Upgrade

From the VM:

```bash
sudo snip-enterprise upgrade
```

Or log in to the admin console at port 30080 and click **Check for updates**.

## Reset (if needed)

If you need to start over:

```bash
sudo ./snip-enterprise reset --force
sudo reboot
```

Wait ~30 seconds after reboot, then SSH back in and run the installer again.
