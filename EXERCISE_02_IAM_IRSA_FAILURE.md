# Exercise 2 – IAM / IRSA Failure Investigation

## Overview

This exercise is based on a production incident where an application running inside an Amazon EKS cluster suddenly loses access to an Amazon DynamoDB table.

The application had been working normally, but after some changes, every request to DynamoDB started failing with an **AccessDeniedException**.

Instead of using the IAM Role that was created specifically for the application through **IAM Roles for Service Accounts (IRSA)**, the application unexpectedly started using the IAM Role attached to the worker node.

As a result, every request to DynamoDB was denied because the worker node role did not have permission to access the required table.

The objective of this exercise is to investigate why the application is using the wrong IAM Role, identify the root cause, fix the issue using IRSA correctly, and understand how similar incidents can be prevented in production environments.

---

# Incident Details

## Error observed in the application logs

```text
2026-05-10T08:12:13Z ERROR

botocore.exceptions.ClientError:

An error occurred (AccessDeniedException)
when calling the GetItem operation:

User:
arn:aws:sts::123456789012:assumed-role/eks-nodegroup-role

is not authorized to perform:
dynamodb:GetItem

on resource:
arn:aws:dynamodb:ap-south-1:123456789012:table/customer-data
```

---

## Current Architecture

```
Application Pod
       │
       ▼
Service Account
       │
       ▼
IAM Role (IRSA)
       │
       ▼
Amazon DynamoDB
```

---

# Understanding the Problem

Normally, applications running inside Kubernetes pods should never use the IAM Role attached to the EC2 worker node.

Instead, each application should receive only the permissions it requires using **IAM Roles for Service Accounts (IRSA)**.

This provides:

- least privilege access
- better security
- easier auditing
- workload isolation

However, in this incident, the application was using:

```
eks-nodegroup-role
```

instead of the dedicated IRSA IAM Role.

This immediately indicates that IRSA is not functioning correctly.

---

# Goal of this Investigation

The investigation focuses on answering three questions.

1. Why is the application using the worker node IAM Role?

2. Why is IRSA not working?

3. How can the issue be fixed permanently?

---

# Background

## What is IRSA?

IRSA stands for **IAM Roles for Service Accounts**.

It allows Kubernetes pods to securely assume an IAM Role without storing AWS credentials inside the application.

Instead of sharing one IAM Role across the entire node, each application can receive its own permissions.

Example:

```
Inventory Service
        ↓
Inventory ServiceAccount
        ↓
Inventory IAM Role
        ↓
Inventory DynamoDB Table
```

Another application can use an entirely different IAM Role.

```
Payment Service
        ↓
Payment ServiceAccount
        ↓
Payment IAM Role
        ↓
Payment Secrets
```

This follows AWS security best practices.

---

# Expected Authentication Flow

When everything is configured correctly, authentication happens in the following order.

```
Application

↓

Pod

↓

Kubernetes ServiceAccount

↓

OIDC Token

↓

AWS STS AssumeRoleWithWebIdentity

↓

IAM Role (IRSA)

↓

Temporary AWS Credentials

↓

DynamoDB
```

The worker node IAM Role is never used.

---

# What Actually Happened

Instead of following the IRSA flow, authentication followed this path.

```
Application

↓

Pod

↓

EC2 Instance Metadata

↓

Worker Node IAM Role

↓

Access Denied
```

The SDK could not obtain credentials through IRSA.

Therefore it automatically fell back to the worker node credentials.

---

# How This Incident Can Be Simulated

The issue can be reproduced intentionally inside an EKS cluster.

## Step 1

Create an EKS cluster.

Worker nodes receive the IAM Role

```
eks-nodegroup-role
```

This role intentionally does not have permission to access DynamoDB.

---

## Step 2

Create a DynamoDB table.

Example:

```
customer-data
```

---

## Step 3

Create a dedicated IAM Role for the application.

Permissions:

```
dynamodb:GetItem

dynamodb:PutItem

dynamodb:UpdateItem
```

Trust relationship:

```
sts:AssumeRoleWithWebIdentity
```

---

## Step 4

Create a Kubernetes ServiceAccount.

Example

```yaml
apiVersion: v1
kind: ServiceAccount

metadata:

  name: customer-app

  annotations:

    eks.amazonaws.com/role-arn:
      arn:aws:iam::<account-id>:role/customer-irsa-role
```

---

## Step 5

Deploy the application.

The application uses the ServiceAccount.

Everything works correctly.

---

## Step 6

Now intentionally introduce an error.

Examples include:

- remove the annotation
- use the wrong ServiceAccount
- incorrect IAM trust policy
- OIDC provider missing
- wrong namespace

Redeploy the application.

Now every DynamoDB request starts failing.

Exactly the same behaviour as the case study.

---

# Investigation Process

The first step is to inspect the error message carefully.

```
User:

arn:aws:sts::123456789012:
assumed-role/eks-nodegroup-role
```

This is the biggest clue.

The application is not using the IRSA Role.

It is using the worker node role.

Therefore the problem is related to authentication rather than DynamoDB itself.

---

# Possible Root Causes

Several configuration mistakes can cause this behaviour.

---

## 1. ServiceAccount Annotation Missing

The ServiceAccount should contain:

```yaml
annotations:

  eks.amazonaws.com/role-arn:
```

If this annotation is missing, Kubernetes never provides an IAM Role.

The SDK automatically falls back to the node IAM Role.

---

## 2. Wrong ServiceAccount

Sometimes the Deployment uses

```yaml
serviceAccountName: default
```

instead of

```
customer-app
```

In this situation IRSA never activates.

---

## 3. OIDC Provider Not Configured

IRSA depends on an IAM OIDC provider.

Without it, AWS STS cannot issue temporary credentials.

Pods then use the worker node role instead.

---

## 4. Incorrect Trust Relationship

The IAM Role must trust the ServiceAccount.

Example:

```
system:serviceaccount:default:customer-app
```

If the namespace or ServiceAccount name is incorrect, AWS refuses the request.

---

## 5. Wrong Namespace

Suppose the IAM Role trusts

```
production/customer-app
```

but the pod runs inside

```
default
```

Authentication fails.

---

## 6. IAM Policy Missing

The IAM Role may exist correctly but not contain

```
dynamodb:GetItem
```

Permission would still be denied.

---

## 7. Application Restart Not Performed

Sometimes the ServiceAccount is corrected but the existing pods continue using old credentials.

Restarting the Deployment refreshes the credentials.

---

# Root Cause Found

After analysing the error, the primary issue is clear.

IRSA authentication failed.

Since AWS SDK could not obtain credentials using IRSA, it automatically used the EC2 Instance Metadata Service and assumed the worker node IAM Role.

The worker node IAM Role does not contain permission to read the DynamoDB table.

Therefore every request returned

```
AccessDeniedException
```

---

# Resolution

The issue can be fixed by restoring proper IRSA configuration.

---

## Fix 1

Verify the ServiceAccount annotation.

```yaml
annotations:

  eks.amazonaws.com/role-arn:
```

must point to the correct IAM Role.

---

## Fix 2

Verify the Deployment.

```yaml
serviceAccountName: customer-app
```

must match the ServiceAccount.

---

## Fix 3

Verify the IAM Trust Policy.

Ensure that

- namespace
- ServiceAccount name
- OIDC provider

all match correctly.

---

## Fix 4

Verify IAM Permissions.

The IAM Role should include permissions such as

```
dynamodb:GetItem

dynamodb:PutItem

dynamodb:UpdateItem
```

for the required DynamoDB table.

---

## Fix 5

Restart the Deployment.

```bash
kubectl rollout restart deployment customer-app
```

The application now receives fresh temporary credentials through IRSA.

---

# Expected Result After Fix

Authentication now follows the correct flow.

```
Application

↓

ServiceAccount

↓

OIDC

↓

AWS STS

↓

IRSA IAM Role

↓

Temporary Credentials

↓

DynamoDB
```

The application can successfully perform

```
GetItem
```

without any AccessDenied errors.

---

# Verification Steps

After applying the fix, verify the following.

### Verify the ServiceAccount

```bash
kubectl get serviceaccount customer-app -o yaml
```

---

### Verify Deployment

```bash
kubectl describe deployment customer-app
```

Ensure the correct ServiceAccount is being used.

---

### Verify the Pod

```bash
kubectl describe pod <pod-name>
```

Confirm the pod uses the expected ServiceAccount.

---

### Verify AWS Identity

Run inside the container.

```bash
aws sts get-caller-identity
```

Expected output:

```
customer-irsa-role
```

Not

```
eks-nodegroup-role
```

---

### Test DynamoDB Access

Execute a sample

```
GetItem
```

request.

The request should succeed.

---

# Preventive Measures

To reduce the chances of similar incidents in production, the following practices should be followed.

- Use a dedicated ServiceAccount for every application.
- Never allow production applications to use the default ServiceAccount.
- Follow the principle of least privilege when creating IAM policies.
- Review IAM Trust Policies during every deployment.
- Validate OIDC configuration while creating EKS clusters.
- Include IRSA validation in CI/CD pipelines.
- Use Infrastructure as Code to manage IAM Roles and ServiceAccounts.
- Regularly audit IAM Roles using AWS IAM Access Analyzer.
- Enable CloudTrail logging for AssumeRoleWithWebIdentity events.
- Monitor authentication failures using CloudWatch alarms.
- Periodically verify the IAM identity from inside application pods.

---

# Lessons Learned

This incident highlights how a small configuration mistake can completely change the authentication flow inside Amazon EKS.

Although the application itself was healthy, an incorrect IRSA configuration forced the AWS SDK to use the worker node IAM Role.

Since the worker node role lacked the required DynamoDB permissions, every database request failed.

Proper ServiceAccount configuration, correct IAM trust relationships, and regular validation of IRSA settings are essential for secure and reliable Kubernetes workloads running on AWS.

---

# Conclusion

This case study demonstrates the importance of IAM Roles for Service Accounts (IRSA) in Amazon EKS.

IRSA enables each Kubernetes workload to receive only the permissions it requires, improving both security and operational reliability. When IRSA is configured incorrectly, applications silently fall back to the worker node IAM Role, which often results in authorization failures such as the `AccessDeniedException` observed in this incident.

By carefully investigating the authentication flow, validating the ServiceAccount, IAM Role, trust relationship, and OIDC configuration, the issue can be resolved quickly. Following AWS best practices, automating configuration checks, and continuously monitoring IAM authentication events help prevent similar incidents from occurring in future deployments.