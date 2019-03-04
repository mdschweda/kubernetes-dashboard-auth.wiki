Options are defined within [config.yaml](https://github.com/mdschweda/kubernetes-dashboard-auth/blob/master/deploy/config.yaml). While some options have sane defaults, you must specify a few settings before deploying the application. Execute the following command to apply the configuration:

```bash
kubectl apply -f config.yml
```

Configuration errors and warnings are logged during startup (`kubectl logs`). You can print out the configuration of a running instance by starting the application with the `--show-config` or `-sc` switch:

```bash
kubectl exec $(kubectl get po --selector=app.kubernetes.io/name=kubernetes-dashboard-auth -o jsonpath="{.items[0].metadata.name}") -- node /app/index.js -sc
```

## General options

Options in bold are required.

| Option  | Description  | Default  |
|---------|--------------|----------|
| **`auth.provider`**  | The authentication provider used to validate user accounts.  | - |
| `upstream`  | The url of the dashboard (from within the cluster) | `https://kubernetes-dashboard.kube-system.svc.cluster.local/`  |

## LDAP specific options

Options in bold are required. Entries marked with 🔑 are secrets.

| Option  | Description  | Default  |
|---------|--------------|----------|
| **`auth.ldap.server`** | The LDAP server address. | - |
| **`auth.ldap.bindUser`** | The distinguished name of the account to use when connecting to the LDAP server. | - |
| **`auth.ldap.bindPassword`** 🔑 | The password to use when connecting to the LDAP server. | - |
| `auth.ldap.baseDN` | The distinguished name of the entity where to search in. | - |
| `auth.ldap.userAttribute` | The name of the LDAP attribute that holds the account name. | `sAMAccountName` |

## GitHub specific options

Options in bold are required.

| Option  | Description  | Default  |
|---------|--------------|----------|
| **`auth.github.organization`** | The name of the GitHub organization as displayed in the *URL* of the organization page. | - |

## Azure AD specific options

Options in bold are required. Entries marked with 🔑 are secrets.

| Option  | Description  | Default  |
|---------|--------------|----------|
| **`auth.azuread.tenant`** | The id of the Azure AD tenant as displayed in the "Properties" blade ("Directory ID") | - |
| **`auth.azuread.client.id`** | The application ID as displayed in the "Overview" blade of the app. | - |
| **`auth.azuread.client.secret`** 🔑 | The client secret value as displayed in the "Certificates & secrets" blade of the app. | - |

See [Set up Azure AD](AzureAd) for detailed instructions.

## Access control list

The access control list for authorization of users is defined separately inside [acl.yaml](https://github.com/mdschweda/kubernetes-dashboard-auth/blob/master/deploy/acl.yaml). See the [installation guide](Installation#defining-access-levels) for details.
