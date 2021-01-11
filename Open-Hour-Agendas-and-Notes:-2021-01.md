# 2021-JAN-07 Open Hour Agenda

- General Updates
- Docs Working Group
- Salt Lifecycle Enforcement
- General Q&A
- YouTube Video [Link](https://youtu.be/WnL9X6c1Nhk)
- PDF of Slides can be found [here](https://github.com/saltstack/community/blob/master/doc/Open%20Hour%202021-JAN-07.pdf)

# 2021-JAN-07 Meeting Notes

## General Updates

- New branding and more communication coming January. Look for these on social media, mailing lists, here, etc.
  - Repo where they are to be created: https://gitlab.com/saltstack/open/salt-branding-guide
- Virtual Meetups every month, US time and EU time - more details will be communicated
- [Salt Air](https://www.youtube.com/playlist?list=PL9svBjLDUl_9WDaksfznr61kMBbmRUyAq) is being revived: look for communications, links, and updates
- We are migrating the `2019.x` and no-longer-supported OS packages to `archive.repo.saltstack.com`
  - See [**Salt Lifecycle Enforcement**](#salt-lifecycle-enforcement) below for more info

## Docs Working Group

- Today!
- Thursdays, 2PM US MT / 8PM UTC
  - Weekly rotations between Working Group Zoom calls, and Twitch Docs Clinic streams
- Calendar links HTML Link / ICS Link

## Salt Lifecycle Enforcement

After 2021-JAN-19, all unsupported 2019.2.x packages, and End-of-Life Operating Systems (including Debian 8, Ubuntu 14.04, Amazon Linux 1, and CentOS/RHEL 6) will no longer be available from repo.saltstack.com. These packages are currently available on archive.repo.saltstack.com, which will be their new home from then onward.

As detailed in [SEP 22: Move old-releases to a different domain name/URL](https://github.com/saltstack/salt-enhancement-proposals/blob/master/accepted/0022-old-releases.md), unsupported releases will be moved to a separate URL to ensure our end-users are making deliberate decisions to download and use unsupported and possibly vulnerable packages of Salt.

For more information on our support policies, reference the following:
- [Salt: Product Lifecycle](https://www.saltstack.com/product-support-lifecycle/)
- [Salt: Supported Operating Systems](http://get.saltstack.com/rs/304-PHQ-615/images/SaltStack-Supported-Operating-Systems.pdf)

## General Q&A

> Wayne's PR: Updating the Contributing Guide

It's close! A major, much-needed update to the contributing guide is being done via https://github.com/saltstack/salt/pull/57645

> Memory leak issues in Magnesium: are they resolved?

Changes were reverted in the latest point release for Magnesium to address the memory leak issues. The Aluminium release will not be impacted by this.

> DeltaProxy: Can it be open-sourced? It would be incredibly beneficial for network management in situations, and there are community concerns on the future of network device management via salt without the improvements from DeltaProxy. The community chat has also brought up resistance from network teams when it comes to Salt adoption.

Good questions. What is DeltaProxy? Currently, DeltaProxy is an Enterprise-only feature:

> Salt can target network devices through Salt proxy minions, which can be used by both enterprise and non-enterprise users of Salt. Proxy minions allow you to control network devices that, for whatever reason, cannot run the standard Salt minion service. Examples include:
>
> - Network gear that has an API but runs a proprietary operating system
> - Devices with limited CPU or memory
> - Devices that could run a minion but will not for security reasons
> 
> A proxy minion acts as an intermediary between the master and the device it represents. The proxy minion runs on the master and then translates commands from the master to the device as needed.
>
> By acting as an intermediary for the actual minion, proxy minions eliminate the need to establish a constant connection from a master to a minion. Proxy minions generally only open a connection to the actual minion when necessary.
> 
> Proxy minions also reduce the amount of CPU or memory the minion must spend checking for commands from the master. Proxy minions use the master’s CPU or memory to check for commands. The actual minion only needs to use CPU or memory to run commands when needed.
>
> What's the difference between DeltaProxy and general Salt proxy minions? Normally, you would create a separate instance of a proxy minion for each device that needs to be managed. However, this doesn’t always scale well if you have thousands of devices. Running several thousand proxy minions can require a lot of memory and CPU.
>
> A delta proxy minion can solve this problem: it makes it possible to run one minion that acts as the intermediary between the master and the many network devices it can represent. In this scenario, one device (the delta proxy min-ion on the master) runs several proxies. This configuration boosts performance and improves the overall scalability of the network.
> 
> For more information about Salt proxy minions, reference:
> - [Salt proxy minions](https://docs.saltstack.com/en/latest/topics/proxyminion/index.html)
> - [Salt proxy modules](https://docs.saltstack.com/en/latest/ref/proxy/all/index.html#all-salt-proxy)

We wouldn't want the community to find themselves duplicating the efforts put forth by a feature like DeltaProxy, when it could potentially be open sourced and made accessible to the wider community. We'll be taking the community feedback internally, and see whether contributions can be made upstream to Salt itself. This will depend on the Enterprise product owners at VMware, and the strategic decisions made around DeltaProxy availability.