# Salt CI Job Links

We have lots of jobs, that have different triggers and locations that is not
obvious to the public.  This is to publicly document in a centralized location
where everything is.

# Docs, Lint, Pre-commit
Every Branch Push and every 6 hours, and PRs
- https://jenkinsci.saltstack.com/job/pr-docs/job/master/
- https://jenkinsci.saltstack.com/job/pr-lint/job/master/
- https://jenkinsci.saltstack.com/job/pr-pre-commit/job/master/

# Slow Jobs
Branch every 6 hours
- https://jenkinsci.saltstack.com/job/pr-amazon2-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-archlts-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-cloud/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-m2crypto-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-proxy-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-pycryptodome-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-tcp-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos8-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-debian10-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-debian9-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-fedora31-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-fedora32-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-macosxhighsierra-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-macosxmojave-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-opensuse15-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-m2crypto-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-proxy-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-pycryptodome-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-tcp-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1804-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu2004-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-windows2016-py3-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-windows2019-py3-slow/job/master/

# Fast Jobs
Every Branch Push and PRs, They can technically run the slow tests if a comment says `re-run full all` or it is done manually from jenkins

- https://jenkinsci.saltstack.com/job/pr-amazon2-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-archlts-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-m2crypto/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-proxy/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-pycryptodome/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-tcp/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos8-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-debian10-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-debian9-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-fedora31-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-fedora32-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-macosxhighsierra-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-macosxmojave-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-opensuse15-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-m2crypto/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-proxy/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-pycryptodome/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-tcp/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1804-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu2004-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-windows2016-py3/job/master/
- https://jenkinsci.saltstack.com/job/pr-windows2019-py3/job/master/

# Pytest Fast Jobs
Every Branch Push and every 6 hours
- https://jenkinsci.saltstack.com/job/pr-amazon2-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-archlts-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-cloud-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-m2crypto-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-pycryptodome-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-tcp-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos8-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-debian10-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-debian9-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-fedora31-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-fedora32-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-macosxhighsierra-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-macosxmojave-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-opensuse15-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-m2crypto-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-pycryptodome-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-tcp-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1804-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu2004-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-windows2016-py3-pytest/job/master/
- https://jenkinsci.saltstack.com/job/pr-windows2019-py3-pytest/job/master/

# Pytest Slow Jobs
Branch every 6 hours
- https://jenkinsci.saltstack.com/job/pr-amazon2-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-archlts-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-m2crypto-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-pycryptodome-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos7-py3-tcp-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-centos8-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-debian10-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-debian9-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-fedora31-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-fedora32-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-macosxhighsierra-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-macosxmojave-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-opensuse15-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-m2crypto-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-pycryptodome-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1604-py3-tcp-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu1804-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-ubuntu2004-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-windows2016-py3-pytest-slow/job/master/
- https://jenkinsci.saltstack.com/job/pr-windows2019-py3-pytest-slow/job/master/

# Gitlab Jobs
Twice a week on the master branch
- https://gitlab.com/saltstack/open/salt/-/pipelines

# Packaging Jobs
Every other day, merges to salt-pkg and MRs to salt-pkg
- https://gitlab.com/saltstack/open/salt-pkg/-/pipelines

Master branch dumps artifacts here:
- https://artifactory.saltstack.net/ui/repos/tree/General/open-debian-staging
- https://artifactory.saltstack.net/ui/repos/tree/General/open-rpm-staging

