# 2020-DEC-17 Open Hour Agenda

- General updates
- Docs Clinic Today
- Existing SEPs
- Discussion and Q&A

# 2020-DEC-17 Meeting Notes



# 2020-DEC-10 Open Hour Agenda

- General updates
- How-to: use salt to update salt minions salt version
- Docs Working Group
- Existing SEPs
- Discussion and Q&A
- [PDF of the slide deck](https://github.com/saltstack/community/blob/master/doc/Open%20Hour%202020-DEC-10.pdf)
- [YouTube Video Link](https://youtu.be/wh83jyqlFYI)

## 2020-DEC-10 Open Hour Meeting Notes 

## General Updates

### Bugfix Release: Dec 16th, Wednesday

- Fixed in 3002.2
- Fixes in versions: 3001, 3000, and 2019
- Affect Salt-SSH using TTY and issues with the generated key with SSH, it was setting a password of open and closed quotes instead of not setting a password. Closed issue describing the fix in 3002.2: https://github.com/saltstack/salt/issues/58922 

### Community Calendar

- Google Calendar still exists and has the same information with new meeting IDs [Google Calendar](https://calendar.google.com/calendar/u/0/r?cid=c2FsdHN0YWNrLmNvbV9tZDczYzN1ZmNzMmVxYnNtbW5pa2U0ZW04MEBncm91cC5jYWxlbmRhci5nb29nbGUuY29t) until the end of the year
- New Outlook Calendar links [HTML](https://outlook.office365.com/owa/calendar/105f69bacd4541baa849529aed37eb2d@vmware.com/434ec2155b2b4cce90144c87f0dd03d56626754050155294962/calendar.html) or [ICS](https://outlook.office365.com/owa/calendar/105f69bacd4541baa849529aed37eb2d@vmware.com/434ec2155b2b4cce90144c87f0dd03d56626754050155294962/calendar.ics)

### How-to use salt to update salt minions salt version

- Docs: How-to: use salt to update minions to new salt version
https://docs.saltstack.com/en/latest/faq.html#what-is-the- best-way-to-restart-a-salt-minion-daemon-using-salt-after-upgrade
_From Wayne quick transcription on IRC live:_
- gareth> not sure about packages, but I think an upgrade on a systemd platform will restart salt >you can't just do a `salt \* service.restart`, because it drops the return message >a salt runner can be helpful
- Erik> when we do config updates we use a cmd.run with bg=True to do a salt-call service restart
- gareth> salt-call with start its *own* minion
- erik> yeah, it's not in its own cgroup
- Andrew> Just have a 3000.2 memory leak question
(3002?)
- > what is the style of memory leak I should look for?
(assorted memory leak discussion) nothing new

## The Documentation Group, and Docs Clinics

- Docs Working Group today 2 PM MST
- Checkout the [SaltStack Documentation playlist on YouTube](https://www.youtube.com/watch?v=-zVgjhsFv1U&list=PL9svBjLDUl_9uKyNTiBHjO6HDmquR83Ja)

## Existing SEPs

[All PRs in the SEPs repo](https://github.com/saltstack/salt-enhancement-proposals/) represent open discussions on **Salt Enhancement Proposals**.

- Several current SEPs
- We want to hear from you!
- We will continue to work through these and looking at the process
- Community Advisory Board in the new year

## Discussion Q&A
_From Wayne live transcript in IRC:_

- ??> when will the new community site appear?
- sage> not sure, but we should know about it in January, I'm pushing for the community site to be release in January
- sage> had an internal meeting with the VMWare open source group(s) and there's some really good resources and support there
- Ken> Do we know what's happening with CentOS8?
- Tom> we'll probably still be supporting CentOS (stream) > there's a "rocky" linux, that might maintain the CentOS-style > a lot of people are invested in making a stable CentOS release, so we'll have to see what comes out of this (not unexpected) disruption
- sage> in the past we've had roadmaps where we show a timeline for support, and even a future roadmap for support > right now it's just an idea, but this could be useful for this type of circumstance
- Erik> Are we using Python 3.9 yet?
- Wayne> I know it's in our Nox config
- Bryce> Yeah, Fedora is already on 3.9, so that's out there
- Erik> Working on a PR for some yum bit rot. Newer distros name some of these plugins differently
- Sage> I was looking through the backlog and noticed that there was something still assigned to Erik - not sure if you're actually working on it
- sage> we'll be off for a couple of weeks at the holidays

# 2020-DEC-03 Open Hour Agenda

- General updates
- Point Release
- Docs Working Group
- Existing SEPs
- Discussion and Q&A
- [PDF of the slide deck](https://github.com/saltstack/community/blob/master/doc/Open%20Hour%202020-DEC-03.pdf)
- [YouTube Video Link](https://youtu.be/WBYGJPRQAdg)

## 2020-DEC-03 Open Hour Meeting Notes 

## General Updates

### Bugfix Release: Dec 16th, Wednesday

- Fixed in 3002.2
- Fixes in versions: 3001, 3000, and 2019
- Affect Salt-SSH using TTY and issues with the generated key with SSH, it was setting a password of open and closed quotes instead of not setting a password. Closed issue describing the fix in 3002.2: https://github.com/saltstack/salt/issues/58922 

### Community calendar

- Google Calendar still exists and has the same information with new meeting IDs [Google Calendar](https://calendar.google.com/calendar/u/0/r?cid=c2FsdHN0YWNrLmNvbV9tZDczYzN1ZmNzMmVxYnNtbW5pa2U0ZW04MEBncm91cC5jYWxlbmRhci5nb29nbGUuY29t) until the end of the year
- New Outlook Calendar links [HTML](https://outlook.office365.com/owa/calendar/105f69bacd4541baa849529aed37eb2d@vmware.com/434ec2155b2b4cce90144c87f0dd03d56626754050155294962/calendar.html) or [ICS](https://outlook.office365.com/owa/calendar/105f69bacd4541baa849529aed37eb2d@vmware.com/434ec2155b2b4cce90144c87f0dd03d56626754050155294962/calendar.ics)

- Community Website has wrong links this week, and Sage will follow up to be sure it is corrected as of today (DEC-03) had old Zoom links.

Do you want to get more involved in `salt` and the SaltStack community? Get involved:
- [SaltStack Working Groups project on GitHub](https://github.com/saltstack/community)
- [SaltStack Community Wiki](https://github.com/saltstack/community/wiki)
- [Salt’s Contributor Guide](https://docs.saltstack.com/en/latest/topics/development/contributing.html)
- [Join our Community Slack](https://saltstackcommunity.herokuapp.com/)
- [IRC on Freenode](https://webchat.freenode.net/#salt)
- [SaltStack YouTube channel](https://www.youtube.com/user/SaltStack)
- [SaltStackInc Twitch channel](https://www.twitch.tv/saltstackinc)

## The Documentation Group, and Docs Clinics

- Docs Working Group today 2 PM MST
  - Will be streaming on [SaltStackInc Twitch](https://www.twitch.tv/saltstackinc)
- Checkout the [SaltStack Documentation playlist on YouTube](https://www.youtube.com/watch?v=-zVgjhsFv1U&list=PL9svBjLDUl_9uKyNTiBHjO6HDmquR83Ja)

## Existing SEPs

[All PRs in the SEPs repo](https://github.com/saltstack/salt-enhancement-proposals/) represent open discussions on **Salt Enhancement Proposals**.

- Several current SEPs
- We want to hear from you!
- We will continue to work through these and looking at the process
- Community Advisory Board in the new year
- Rough consensus overall in the SEPs, we have to make compromises, not to be perfect, but to hear from the community and give the community a voice
- Suggested: Polling within the SEPs process, discussions don't reach an obvious conclusion
   - Using the GitHub Pull Request approval process as a vote or poll, can put in more details with approval or not
   - Constructively disagree may not work exactly, we can take a look at that piece of the process and solidify
   - RSS Feed on the PRs may be available in GitHub or on the Community Website
- Soliciting feedback through all the communication platforms
- Community.SaltStack.com - one source of truth, 
   - Currently SEPs are not listed suggested to add at least a link
- SEPs are listed in the What's Happening Post each week and suggested: put more details or where each stands in the process
- Dedicated SEP channel in the Salt Community slack #sep
  - help to pull conversations from #general to #sep
- We need to communicate through the mailing lists for SEPs, as well
- Drafting more SEPs

## Discussion Q&A

- New branding for Salt, Janae will communicate via poll or survey on the new branding prior to finalization
- Subreddit comment about not knowing about the Community Slack, this is obviously a huge miss
- Website is getting an overhaul and will be a single source of truth
- [Hacks podcast](https://www.saltstack.com/the-hacks/) this week was on Open Source
- Community is a huge focus for 2021 and Janae is building a roadmap
- Bringing back MeetUps - Virtual and hopefully in person later in the year, looking for speakers and topics, we want to promote our community! If you are interested contact Janae@saltstack.com
- There is more coming soon! let us know if you have suggestions
- Updating Tutorial Docs
- SaltConf21 does not equal Dang Spice even if the closed captioning thinks so
- MDM was being looked at by the MacOS Working Group and they pivoted to support for Big Sur (not Big Sister like the closed captioning captured), we will get an update at their next meeting this month and communicate
- We have not supported Android or for mobile devices, support for Apple laptops, but mainly we have supported Linux and Windows laptops
- MacOS Working Group wanted to rethink the use of how they had approached device management, originally they were thinking of using proxy minions now they are thinking of Salt interacting with a service (not assault underwear as the closed captioning caught at 56:32 laughter ensued) like MDM service
