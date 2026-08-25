# ocp-gitops

GitOps manifests for OpenShift 4.19, managed by Argo CD and organized per environment.
This repository contains the declarative configuration for the platform and infrastructure services; it does not contain operational credentials.

## What it includes

- Argo CD bootstrap for bare metal and vSphere environments;
- separate Argo CD projects and applications per area;
- configurations for ACM, AAP, ODF, LDAP, Quay, Kafka, observability and other services;
- overlays to distinguish the local cluster from `cluster2`;
- reusable Kustomize manifests across environments.

## Structure

```text
argocd/
  app-projects/       Argo CD Projects
  applications/       Applications per environment
  bootstrap/          Root Application
infrastructure/
  <component>/base/   Common configuration
  <component>/overlays/
                      Cluster-specific customizations
```

Each component follows the Kustomize `base` + `overlays` pattern where needed. To add a service, create the common configuration in `base`, add the required overlays, and register it in the correct environment's Argo CD application.

## Prerequisites

- reachable OpenShift 4.19 cluster using `oc`;
- Argo CD installed via the Red Hat OpenShift GitOps Operator;
- administrative access sufficient to create namespaces, operators and CRDs;
- Git repository reachable from the `openshift-gitops` namespace;
- secrets and keys provided separately from the repository.


## Initial configuration

### 1. Configure Argo CD access

If a group should administer Argo CD, add an RBAC rule to the `ArgoCD` resource `openshift-gitops`:

```yaml
rbac:
  defaultPolicy: ''
  policy: |
    g, system:cluster-admins, role:admin
    g, cluster-admins, role:admin
    g, group-a, role:admin
  scopes: '[groups]'
```

Grant the controller additional permissions only if required by the cluster's operational model. The `cluster-admin` role is very broad:

```bash
oc adm policy add-cluster-role-to-user cluster-admin \
  system:serviceaccount:openshift-gitops:openshift-gitops-argocd-application-controller
oc adm policy add-cluster-role-to-user cluster-admin \
  system:serviceaccount:openshift-gitops:openshift-gitops-argocd-server
```

### 2. Configure repository access

Create an Argo CD Secret in the `openshift-gitops` namespace using a PAT with the minimum required scope. Replace the values in angle brackets before applying:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: repo-ocp-gitops
  namespace: openshift-gitops
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  type: git
  name: ocp-gitops
  project: default
  url: https://github.com/<owner>/<repository>.git
  username: <git-username>
  password: <git-pat>
type: Opaque
```

Apply the file from a secure source; do not commit it:

```bash
oc apply -f repo-secret.local.yaml
```

### 3. Provide component Secrets

Components that use cloud storage, LDAP, registries or external systems require separate Secrets. Use a secret manager, Sealed Secrets or External Secrets and ensure that encrypted values are produced for the correct cluster. Never place passwords, PATs, AWS/S3 keys, kubeconfigs or private keys in this repository.

## Deploy

Apply the bootstrap for the desired environment:

```bash
oc apply -f argocd/bootstrap/root-app-baremetal.yaml -n openshift-gitops
oc apply -f argocd/bootstrap/root-app-vsphere.yaml -n openshift-gitops
```

Argo CD will create and synchronize the applications defined under `argocd/`. Check synchronization with:

```bash
oc get applications.argoproj.io -n openshift-gitops -w
```

Do not apply both bootstraps to the same cluster simultaneously unless the cluster is designed to receive both configurations.

## Documentation

- [How to structure your GitOps repository with per-cluster Argo CD instances](https://medium.com/@paolocarta_it/how-to-structure-your-gitops-repository-with-per-cluster-argocd-instances-b65bcc937322)
- [Example repository](https://github.com/paolocarta/gitops-argocd-repo-structure/tree/multiple-argocd-instances)
- [OpenShift and Argo CD examples](https://github.com/ocpdude/ocp-argocd)

## License

Distributed under the terms of the [MIT License](LICENSE).