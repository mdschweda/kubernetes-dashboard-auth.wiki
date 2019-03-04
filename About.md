# About

The [Kubernetes dashboard](https://github.com/kubernetes/dashboard) is a <q>general purpose, web-based UI for Kubernetes clusters. It allows users to manage applications running in the cluster and troubleshoot them, as well as manage the cluster itself</q>. Unfortunately, there are no real authentication and authorization capabilities built into the project yet. This authentication proxy augments an existing dashboard instance with individual user authentication and rudimentary role based access control. Currently, the following authentication providers are suported:

* AzureAD
* GitHub
* LDAP
