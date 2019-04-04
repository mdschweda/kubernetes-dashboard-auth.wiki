## Prerequisites

Please, refer to the [Kubernetes dashboard documentation](https://github.com/kubernetes/dashboard/wiki/Installation) if you have not yet installed the dashboard to your cluster.

The server will reuse the dashboard certificate (`kubernetes-dashboard-certs` secret) as the authentication proxy is meant to be the new any ingress point to an existing installation. If no certificate is provided, a self-signed certificate is generated on application startup. Type the following command to inspect the current value:

```bash
kubectl get secret kubernetes-dashboard-certs -n kube-system -o yaml
```

The dashboard documentation covers the topic of [setting up a certificate](https://github.com/kubernetes/dashboard/wiki/Installation#recommended-setup).

## Configuration

Configure the dashboard by adjusting the values inside [config.yaml](https://github.com/mdschweda/kubernetes-dashboard-auth/blob/master/deploy/config.yaml) and apply them with:

```bash
kubectl apply -f config.yaml
```

See the [options page](Options) for details.

## Authorization

Adjust the [access control list](https://github.com/mdschweda/kubernetes-dashboard-auth/blob/master/deploy/acl.yaml) to grant individual access levels on a user, group or general level and apply it with:

```bash
kubectl apply -f acl.yaml
```

The authentication proxy will map a user to a service account by checking the access control list in the following order:

1. Check if the authenticated user is listed under the `user` section
2. Check if the authenticated user's group is listed under the `group` section
3. Use the `fallback` value, if set
4. Deny access to the dashboard

Example ACL:

```yaml
# ...
data:
  users: |
    admin@domain.tld=kube-system/administrator
  groups: |
    Developer=project-x/contributor
    QA=project-x/log-reader
  fallback: kube-system/kubernetes-dashboard
```

You might need to define appropriate roles and service accounts for relevant resources in your cluster. If no entries are present, the dashboard will grant basic dashboard access by setting the default dashboard service account `kube-system/kubernetes-dashboard` as the fallback value.

## Deploying the proxy

Create proxy cluster resources with:

```bash
kubectl apply -f https://raw.githubusercontent.com/mdschweda/kubernetes-dashboard-auth/master/deploy/deployment.yaml
```

## Exposing the proxy

Based on your requirements you could make the proxy available to the outside world via a [LoadBalancer](https://kubernetes.io/docs/concepts/services-networking/) or [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) resource. The folling example illustrates an configuration of [ingress-nginx](https://github.com/kubernetes/ingress-nginx):

```yaml
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: ingress-dashboard
  namespace: kube-system
  labels:
    app.kubernetes.io/name: ingress-dashboard
    app.kubernetes.io/part-of: dashboard
  annotations:
    nginx.ingress.kubernetes.io/ssl-passthrough: "true"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
spec:
  tls:
  - hosts:
    - k8s.domain.tld
    secretName: dashboard-ingress-tls
  rules:
  - host: k8s.domain.tld
    http:
      paths:
      - path: /
        backend:
          serviceName: kubernetes-dashboard-auth
          servicePort: 443

```
