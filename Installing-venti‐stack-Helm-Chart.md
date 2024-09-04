Follow the steps below to install the `venti-stack` Helm chart, which includes Prometheus and Venti with custom configuration.


## 1. Add and Update the Helm Repository

First, add the `kuoss` Helm repository and update it to ensure you're using the latest charts:

```console
$ helm repo add kuoss https://kuoss.github.io/helm-charts
$ helm repo update
```


## 2. Create the `values.yaml` Configuration File

> [!NOTE]  
> Replace `example.com` with your own domain that can be accessed, and ensure that the `example-com-tls` secret contains the appropriate TLS certificates.

Define the configuration for Prometheus and Venti in a `values.yaml` file. This example enables ingress for both services and configures user access for Venti.

```yaml
prometheus:
  server:
    ingress:
      enabled: true
      hosts:
        - prometheus.example.com
      tls:
        - secretName: example-com-tls
          hosts:
            - prometheus.example.com

venti:
  config:
    users:
      - username: admin
        hash: $2a$12$VcCDgh2NDk07JGN0rjGbM.Ad41qVR/YFJcgHp0UGns5JDymv..TOG
        isAdmin: true
      - username: testuser
        hash: $2y$12$LbMigrXXYhtJcQ0kwI5Wue1uYzF20idYdWECtl3P79Ack.GhwnDOO
        isAdmin: false
  ingress:
    enabled: true
    hosts:
      - venti.example.com
    tls:
      - secretName: example-com-tls
        hosts:
          - venti.example.com
```

In this configuration:

Prometheus ingress is enabled, allowing access via `prometheus.example.com`.
Venti is configured with two users: `admin` (administrator) and `testuser` (regular user).
Ingress for Venti is also enabled, accessible via `venti.example.com`.


## 3. (Optional) Test the Configuration by Rendering the Templates

Before installing the Helm chart, you can verify that the templates render correctly using the following command:

```console
$ helm template -n venti-stack vs kuoss/venti-stack -f values.yaml
```

This will render the Kubernetes manifests from the Helm chart and configuration without actually installing anything.


## 4. Install the Helm Chart

To deploy the `venti-stack` in a Kubernetes namespace called `venti-stack`, use the following command:

```console
$ helm upgrade --install --create-namespace -n venti-stack vs kuoss/venti-stack -f values.yaml
```

This command installs or upgrades the `venti-stack` release in the `venti-stack` namespace, applying the settings from your `values.yaml` file.

## 5. Access Venti in Your Browser
Once the installation is complete, you can access Venti by navigating to `https://venti.example.com` in your browser.

- To log in as an administrator, use the credentials:
  - Username: `admin`
  - Password: `admin`
- Alternatively, log in as a regular user with:
  - Username: `testuser`
  - Password: `topsecret`

By following these steps, you'll have a fully operational `venti-stack` with Prometheus and Venti, ready for monitoring and management.