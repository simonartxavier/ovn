# Red Hat GitLab CI

This is a mirror of the upstream OVN instance at
[https://github.com/ovn-org/ovn](https://github.com/ovn-org/ovn).
The GitLab CI pipelines defined under `.gitlab/ci/` mirror the upstream
GitHub Actions workflows and run the same test matrix (unit, system, DPDK,
upgrade, and ovn-fake-multinode tests).

## Runner setup

Pipelines run on a self-hosted GitLab runner that uses a libvirt
custom executor to spin up a fresh Fedora VM per job.  Runner
provisioning scripts and configuration live in a separate
repository:

  https://gitlab.cee.redhat.com/ovn/ovn-gitlab-ci-runner
