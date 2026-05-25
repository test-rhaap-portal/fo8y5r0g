# fo8y5r0g

testing EE environment [SCM] fo8y5r0g

## What's included

### Ansible collections

| Collection | Version | Source |
|---|---|---|
| amazon.aws | - | - |



## Details

- **Tags:** `execution-environment`, `scm`, `fo8y5r0g`


## Use this execution environment

To use this EE, build and push it to your container registry first, then add it in Ansible Automation Platform under Automation Execution > Infrastructure > Execution Environments.

To use it in Ansible Automation Platform:

1. Go to **Automation Execution** > **Infrastructure** > **Execution Environments**.
2. Click **Create execution environment** and enter the image URL.
3. Select this execution environment in your job templates.

## Build details

- **Base image:** `registry.redhat.io/ansible-automation-platform/ee-minimal-rhel8:2.18`
- **Definition file:** `fo8y5r0g.yml`
- **Template file:** `fo8y5r0g-template.yml` - import this into Ansible automation portal to let others create EEs from the same starting point.

To make changes, use this EE's template in Ansible automation portal or rebuild manually with `ansible-builder` and the definition file.
