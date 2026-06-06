# OpenShift RBAC Implementation: ServiceAccount, Role and RoleBinding

## Overview

This project demonstrates the implementation of Role-Based Access Control (RBAC) in OpenShift using:

* ServiceAccount
* Role
* RoleBinding

The objective is to grant a ServiceAccount read-only access to Kubernetes/OpenShift resources such as Pods, Services, and Deployments within a specific namespace.

This project provides hands-on experience with OpenShift authorization, namespace-scoped permissions, and RBAC best practices.

---

## Environment

| Component      | Value               |
| -------------- | ------------------- |
| Platform       | OpenShift           |
| Namespace      | vanshika-devops-dev |
| ServiceAccount | devops-sa           |
| Role           | pod-reader          |
| RoleBinding    | pod-reader-binding  |

---

## Architecture

```text
+-------------------+
|   ServiceAccount  |
|    devops-sa      |
+---------+---------+
          |
          | Bound via RoleBinding
          |
          v
+-------------------+
|    RoleBinding    |
| pod-reader-binding|
+---------+---------+
          |
          | References
          |
          v
+-------------------+
|       Role        |
|    pod-reader     |
+---------+---------+
          |
          | Permissions
          |
          v
+-----------------------------+
| Pods                        |
| Services                    |
| Deployments                 |
+-----------------------------+
```

---

## Project Components

### ServiceAccount

The ServiceAccount acts as an identity for applications, Pods, and automation tools interacting with the OpenShift API.

Verification:

```bash
oc get sa -n vanshika-devops-dev
```

---

### Role

The Role defines namespace-scoped permissions.

Permissions granted:

* Get Pods
* List Pods
* Watch Pods
* Get Services
* List Services
* Watch Services
* Get Deployments
* List Deployments
* Watch Deployments

Verification:

```bash
oc get role -n vanshika-devops-dev
```

---

### RoleBinding

The RoleBinding associates the Role with the ServiceAccount, enabling the ServiceAccount to inherit the permissions defined in the Role.

Verification:

```bash
oc get rolebinding -n vanshika-devops-dev
```

---

## Permission Validation

Verify whether the ServiceAccount can access resources:

```bash
oc auth can-i list pods \
--as=system:serviceaccount:vanshika-devops-dev:devops-sa \
-n vanshika-devops-dev
```

Expected Output:

```text
yes
```

Verify restricted operations:

```bash
oc auth can-i delete pods \
--as=system:serviceaccount:vanshika-devops-dev:devops-sa \
-n vanshika-devops-dev
```

Expected Output:

```text
no
```

---

## OpenShift RBAC Learning

This project demonstrates the following OpenShift concepts:

* Authentication using Service Accounts
* Authorization using RBAC
* Namespace-scoped Roles
* RoleBinding configuration
* Permission validation using `oc auth can-i`
* Principle of Least Privilege

---

## Common Issue Encountered

### RoleBinding Creation Failed

While creating the RoleBinding, the following error was encountered:

```text
error: resource mapping not found for kind "RoleBinding"
```

### Root Cause

The `apiVersion` in the RoleBinding manifest was incorrectly specified as:

```text
rbac.authorization.k8s.io
```

instead of:

```text
rbac.authorization.k8s.io/v1
```

### Resolution

Updated the RoleBinding manifest to use:

```text
apiVersion: rbac.authorization.k8s.io/v1
```

### Important Note

For a RoleBinding:

| Field            | Correct Value                |
| ---------------- | ---------------------------- |
| apiVersion       | rbac.authorization.k8s.io/v1 |
| roleRef.apiGroup | rbac.authorization.k8s.io    |

A common mistake is adding `/v1` to `roleRef.apiGroup`, which is invalid and results in RoleBinding validation errors.

---

## Useful OpenShift Commands

View current project:

```bash
oc project
```

List accessible projects:

```bash
oc projects
```

View roles:

```bash
oc get role -n vanshika-devops-dev
```

View role bindings:

```bash
oc get rolebinding -n vanshika-devops-dev
```

View service accounts:

```bash
oc get sa -n vanshika-devops-dev
```

Check permissions:

```bash
oc auth can-i <verb> <resource>
```

---

## Key Interview Concepts

### What is a ServiceAccount?

A ServiceAccount is an identity used by Pods, applications, and automation tools to authenticate with the Kubernetes/OpenShift API.

### What is a Role?

A Role is a namespace-scoped RBAC object that defines a set of permissions on resources.

### What is a RoleBinding?

A RoleBinding associates a Role with a User, Group, or ServiceAccount, granting the permissions defined in the Role.

### Difference Between Role and ClusterRole

| Role                          | ClusterRole                    |
| ----------------------------- | ------------------------------ |
| Namespace-scoped              | Cluster-scoped                 |
| Access limited to a namespace | Access across the cluster      |
| Bound using RoleBinding       | Bound using ClusterRoleBinding |

---

## Learning Outcome

By completing this project, I gained practical experience with:

* OpenShift RBAC
* Service Accounts
* Roles and RoleBindings
* Authorization and Access Control
* Permission Validation
* OpenShift CLI (`oc`)
* Namespace Security and Governance
* Troubleshooting RBAC Configuration Issues

# 👩‍💻 Author

**Vanshika Jaiswal**

Senior Software Engineer | DevOps Enthusiast