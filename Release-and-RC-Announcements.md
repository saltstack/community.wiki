## 2020-DEC
### Bugfix Releases

We are pleased to announce a release of Salt!

### Release notes can be found here:

https://docs.saltstack.com/en/3001/topics/releases/3001.4.html

https://docs.saltstack.com/en/3001/topics/releases/3000.4.html

https://docs.saltstack.com/en/3001/topics/releases/2019.2.8.html

### Changelog can be found here:

https://github.com/saltstack/salt/blob/master/CHANGELOG.md

### Instructions for installing the latest packages can be found here:

http://repo.saltstack.com

### Sources are available on PyPI:

https://pypi.python.org/pypi/salt/3001.4

https://pypi.python.org/pypi/salt/3000.4

https://pypi.python.org/pypi/salt/2019.2.8

Please note that this means that the version of Salt in /latest/ on the SaltStack repo has changed. If you wish to pin to a specific release rather than updating to the latest version, please follow the instructions on repo.saltstack.com for each distribution.

Thank you, all for your contributions.


## 2020-NOV
### 3002.2 Release
We are pleased to announce the 3002.2 release of Salt!

Release notes can be found here:
https://docs.saltstack.com/en/latest/topics/releases/3002.2.html

Changelog can be found here:
https://github.com/saltstack/salt/blob/master/CHANGELOG.md

Instructions for installing the latest packages can be found here:
http://repo.saltstack.com

Sources are available on PyPI:
https://pypi.python.org/pypi/salt/3002.2

Please note that this means that the version of Salt in /latest/ on the SaltStack repo has changed. If you wish to pin to a specific release rather than updating to the latest version, please follow the instructions on repo.saltstack.com for each distribution.

Thank you, as always, for your contributions.

# 2020-OCT

A Release Candidate (RC1) is now available for Magnesium! Please help us in testing 3002rc1 before the GA release targeted for Wednesday, Oct 21st, 2020. Users can install via bootstrap, pypi, or distribution packages.

    The tag: [https://github.com/saltstack/salt/tree/v3002rc1](https://github.com/saltstack/salt/tree/v3002rc1)
    The PyPi Source: [https://pypi.org/project/salt/3002rc1/](https://pypi.org/project/salt/3002rc1/)
    The RC packages can be found here: [https://repo.saltstack.com/salt_rc/](https://repo.saltstack.com/salt_rc/)
    Installation instructions: [https://docs.saltstack.com/en/master/topics/releases/releasecandidate.html](https://docs.saltstack.com/en/master/topics/releases/releasecandidate.html)

Packages built for the RC:

    Py3:
    RedHat 8
    Amazon Linux 2
    Ubuntu 20.04
    Debian 10
    Windows
    Mac

Please raise issues for the Magnesium RC by using the GitHub Salt Repository New Issue, Bug template and please insert [3002rc1] in the title. Thank you!

# 2020-AUG
## Salt 3001.1 Release Update

As we went to release we noticed Windows 64 bit packages had some problems that were not caught in testing. Those have been corrected and testing is underway, but we will delay the release until Monday Aug 10th at 12pm MT/6pm UTC.

## Point Release Update, August 1 2020

On July 20, we announced that the point release was delayed due to a bug found late in the RC process. The bug caused Salt-api to fail to start on 3001.1. (https://github.com/saltstack/salt/issues/57975). Fixing the bug required 2 different PRs and took longer than planned. During that time, we also found a problem with the manual process and made a mistake in not getting all PRs labeled for the Point Release. We're looking into automation to correct this issue.

When we realized the release wouldn't be ready by July, we announced a new release date of August 6. The problem is we didn't provide any additional explanation for the change. Moving forward, any time there's a change to a release date, we'll share an explanation of why there's a delay. Those changes will be posted across Slack, Salt-Announce, and IRC as well as posted on the Community Wiki.

The list of issues and PRs fixed in 3001.1 is available here: https://github.com/saltstack/salt/projects/16.

#2020-JUN
## Sodium (3001) Release
Posted: June 17, 2020

We are pleased to announce the 3001 release of Salt!

- Release notes can be found here: https://docs.saltstack.com/en/latest/topics/releases/3001.html
- Instructions for installing the latest packages can be found here: http://repo.saltstack.com
- Sources are available on PyPI: https://pypi.python.org/pypi/salt/3001

Please note that this means that the version of Salt in /latest/ on the SaltStack repo has changed. If you wish to pin to a specific release rather than
updating to the latest version, please follow the instructions on repo.saltstack.com for each distribution.

Thank you, as always, for your contributions!

## Sodium (3001) Release Candidate
Posted: June 2, 2020

As we near the release of 3001, a release candidate is available! We would love some help testing 3001rc1 before the GA release targeted for Wednesday. June 17th, 2020. Users can install via bootstrap, pypi, or distribution packages.
- The tag: https://github.com/saltstack/salt/tree/v3001rc1
- The PyPi Source: https://pypi.org/project/salt/3001rc1/
- The RC packages can be found here: https://repo.saltstack.com/salt_rc/
- Installation instructions: https://docs.saltstack.com/en/master/topics/releases/releasecandidate.html

Packages built for the RC:
- Py3:
- RedHat 7
- RedHat 8
- Amazon Linux 2
- Ubuntu 18.04
- Ubuntu 20.04
- Debian 10
- Raspbian 10
- Windows
- Mac

Raise issue for the Sodium RC: Please use the GitHub Salt Repository New Issue, Bug template and please insert  [Sodium RC] in the title, please.

Thank you! 