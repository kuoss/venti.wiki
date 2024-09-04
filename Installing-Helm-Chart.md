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

## 5. (Optional) Verify the Installation

After installing the Helm chart, you can verify that the deployment is successful using the following commands:

```console
$ helm ls -n venti-stack
NAME    NAMESPACE       REVISION        UPDATED                                 STATUS          CHART                   APP VERSION
vs      venti-stack     4               2024-09-04 15:42:22.669683787 +0000 UTC deployed        venti-stack-0.2.2       v0.2.20   
```
```console
$ kubectl -n venti-stack get pod -l app.kubernetes.io/instance=vs
NAME                                     READY   STATUS    RESTARTS   AGE
vs-alertmanager-0                        1/1     Running   0          30m
vs-eventrouter-7968f8c444-pwgdw          1/1     Running   0          30m
vs-fluent-bit-5669c                      1/1     Running   0          30m
vs-kube-state-metrics-76c7688bbd-rlmj2   1/1     Running   0          30m
vs-lethe-64754bfccf-p4cj6                2/2     Running   0          30m
vs-node-exporter-x75pd                   1/1     Running   0          30m
vs-prometheus-server-5d84d9c5ff-m76vt    2/2     Running   0          30m
vs-venti-6448ff7769-9rcs7                1/1     Running   0          30m
```
```console
$ kubectl -n venti-stack get ing -l app.kubernetes.io/instance=vs
NAME                   CLASS   HOSTS                    ADDRESS       PORTS     AGE
vs-prometheus-server   nginx   prometheus.example.com   12.34.56.78   80, 443   30m
vs-venti               nginx   venti.example.com        12.34.56.78   80, 443   30m
```

## 6. Access Venti in Your Browser
Once the installation is complete, you can access Venti by navigating to `https://venti.example.com` in your browser.

- To log in as an administrator, use the credentials:
  - Username: `admin`
  - Password: `admin`
- Alternatively, log in as a regular user with:
  - Username: `testuser`
  - Password: `topsecret`

By following these steps, you'll have a fully operational `venti-stack` with Prometheus and Venti, ready for monitoring and management.