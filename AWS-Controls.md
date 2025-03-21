# ECS

## aws.controls.ecs.1

### Explanation

Require Amazon ECS Fargate Services to run on the latest Fargate platform version

### Remediation

Set `platform_version` to `LATEST`

### References

[Control Tower CT.ECS.PR.1](https://docs.aws.amazon.com/controltower/latest/controlreference/ecs-rules.html#ct-ecs-pr-1-description), [FSBP ECS.10](https://docs.aws.amazon.com/securityhub/latest/userguide/ecs-controls.html#ecs-10)

## aws.controls.ecs.2

### Explanation

Require any Amazon ECS cluster to have container insights activated

### Remediation

Add

```terraform
setting {
  name  = "containerInsights"
  value = "enabled"
}
```

### References

[Control Tower CT.ECS.PR.2](https://docs.aws.amazon.com/controltower/latest/controlreference/ecs-rules.html#ct-ecs-pr-2-description), [FSBP ECS.12](https://docs.aws.amazon.com/securityhub/latest/userguide/ecs-controls.html#ecs-12)

## aws.controls.ecs.3

### Explanation

Require any Amazon ECS task definition to specify a user that is not the root

### Remediation

Set `user` to a non-root user for all containers in `container_definitions`.

### References

[Control Tower CT.ECS.PR.3](https://docs.aws.amazon.com/controltower/latest/controlreference/ecs-rules.html#ct-ecs-pr-3-description)

## aws.controls.ecs.4

### Explanation

Require Amazon ECS tasks to use 'awsvpc' networking mode

### Remediation

Set `network_mode = "awsvpc"`

### References

[Control Tower CT.ECS.PR.4](https://docs.aws.amazon.com/controltower/latest/controlreference/ecs-rules.html#ct-ecs-pr-4-description)

## aws.controls.ecs.5

### Explanation

Require an active Amazon ECS task definition to have a logging configuration

### Remediation

Set `logConfiguration` for each container in `container_definitions`.

### References

[Control Tower CT.ECS.PR.5](https://docs.aws.amazon.com/controltower/latest/controlreference/ecs-rules.html#ct-ecs-pr-5-description), [FSBP ECS.9](https://docs.aws.amazon.com/securityhub/latest/userguide/ecs-controls.html#ecs-9)

## aws.controls.ecs.6

### Explanation

Require Amazon ECS containers to allow read-only access to the root filesystem

### Remediation

Set `readonlyRootFilesystem = "true"` for each container in `container_definitions`.

### References

[Control Tower CT.ECS.PR.6](https://docs.aws.amazon.com/controltower/latest/controlreference/ecs-rules.html#ct-ecs-pr-6-description), [FSBP ECS.5](https://docs.aws.amazon.com/securityhub/latest/userguide/ecs-controls.html#ecs-5)

## aws.controls.ecs.7

### Explanation

Require an Amazon ECS task definition to have a specific memory usage limit

### Remediation

Set `memory` for each container in `container_definitions`.

### References

[Control Tower CT.ECS.PR.7](https://docs.aws.amazon.com/controltower/latest/controlreference/ecs-rules.html#ct-ecs-pr-7-description)

## aws.controls.ecs.8

### Explanation

Require Amazon ECS task definitions to have secure networking modes and user definitions. This rule applies to tasks that use `network_mode = "host"`.

### Remediation

Set `privileged = false` and `user` to a non-root user for each container in `container_definitions`.

### References

[Control Tower CT.ECS.PR.8](https://docs.aws.amazon.com/controltower/latest/controlreference/ecs-rules.html#ct-ecs-pr-8-description), [FSBP ECS.1](https://docs.aws.amazon.com/securityhub/latest/userguide/ecs-controls.html#ecs-1)

## aws.controls.ecs.9

### Explanation

Require Amazon ECS services not to assign public IP addresses automatically

### Remediation

Set `assign_public_ip = false`.

### References

[Control Tower CT.ECS.PR.9](https://docs.aws.amazon.com/controltower/latest/controlreference/ecs-rules.html#ct-ecs-pr-9-description), [FSBP ECS.2](https://docs.aws.amazon.com/securityhub/latest/userguide/ecs-controls.html#ecs-2)

## aws.controls.ecs.10

### Explanation

Require that Amazon ECS task definitions do not share the host's process namespace

### Remediation

Set `pid_mode` to something other than `host`.

### References

[Control Tower CT.ECS.PR.10](https://docs.aws.amazon.com/controltower/latest/controlreference/ecs-rules.html#ct-ecs-pr-10-description), [FSBP ECS.3](https://docs.aws.amazon.com/securityhub/latest/userguide/ecs-controls.html#ecs-3)

## aws.controls.ecs.11

### Explanation

Require an Amazon ECS container to run as non-privileged

### Remediation

Set `privileged = false` for each container in `container_definitions`.

### References

[Control Tower CT.ECS.PR.11](https://docs.aws.amazon.com/controltower/latest/controlreference/ecs-rules.html#ct-ecs-pr-11-description), [FSBP ECS.4](https://docs.aws.amazon.com/securityhub/latest/userguide/ecs-controls.html#ecs-4)

## aws.controls.ecs.12

### Explanation

Require that Amazon ECS task definitions do not pass secrets as container environment variables. This rule checks for environment variables `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `ECS_ENGINE_AUTH_DATA`.

### Remediation

Remove the offending environment variables. Prefer using IAM roles if possible. If you must use access keys, store them in SSM or Secrets Manager and use the `secrets` container definition parameter to populate the environment with them.

### References

[Control Tower CT.ECS.PR.12](https://docs.aws.amazon.com/controltower/latest/controlreference/ecs-rules.html#ct-ecs-pr-12-description), [FSBP ECS.8](https://docs.aws.amazon.com/securityhub/latest/userguide/ecs-controls.html#ecs-8)

[Passing secrets safely to an ECS container](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/specifying-sensitive-data.html)

## aws.controls.ecs.12

### Explanation

Require that ECS task sets do not automatically assign public IP addresses

### Remediation

Set `assign_public_ip = false`.

### References

[FSBP ECS.16](https://docs.aws.amazon.com/securityhub/latest/userguide/ecs-controls.html#ecs-16)
