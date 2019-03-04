The [Kubernetes dashboard](https://github.com/kubernetes/dashboard) is a <q>general purpose, web-based UI for Kubernetes clusters. It allows users to manage applications running in the cluster and troubleshoot them, as well as manage the cluster itself</q>. As of now, there are no user based authentication and authorization capabilities built into the project. This authentication proxy augments an existing dashboard instance with individual user authentication and rudimentary role based access control. Currently, the following authentication providers are suported:

* AzureAD
* GitHub
* LDAP

## How it works

Kubernetes defines a few numbers of objects to enforce authentication and authorization for cluster resources:

* **ServiceAccount**: Technical users for non-interactive authentication.
* **(Cluster-)Role**: A set of permissions to a single Kubenetes namespace or the entire cluster.
* **(Cluster-)RoleBinding**: Assigns (Cluster-)Roles to users.

Refer to the [official documentation](https://kubernetes.io/docs/reference/access-authn-authz/controlling-access/) for more details.

Please note:

> Kubernetes does not have objects which represent normal user accounts.

For every service account, Kubenertes generates a secret with an access token. You can access the Kubernetes dashboard by providing this access token and impersonating the associated service account. This authentication proxy offers a layer of indirection by mapping interactive users to service accounts:

![](https://raw.githubusercontent.com/wiki/mdschweda/kubernetes-dashboard-auth/assets/schematic.png)

1. A user tries to access the dashboard.
2. The authentication proxy checks for a valid session.
3. If not authenticated, the user will be prompted with the login dialog.
4. The credentials are validated by an external identity provider.
5. Authorization is performed by matching a service account to the user identity.
6. Subsequent requests will be proxied to the dashboard with the service account's access token on behalf of the user.
