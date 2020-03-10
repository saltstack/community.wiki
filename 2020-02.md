# 2020-02-20

## Agenda: 
- Upcoming events, community.saltstack.com site updates, and future Open Hour topics
- Discussion about Symlinks for 3000
- Point Release
- Overview of Triage process
- Community feedback follow-ups & open conversation

## Housekeeping and announcements:
 - Move to GitLab discussion will be at a later date, Tom is unavailable, today.
 - Video posting: the goal is to post the Monday following a meeting, either the weekly Open Hour or a Working group meeting
 - Meetups revamp - in progress, LA yesterday 18 people very successful
 - March 2 Denver Meetup find it on saltstack.com
    - regular meetups in the regions where we have them already or have people coordinating already
    - if you are in a region without on and are interested in starting one or having one get with Cassandra 
    - there is a community slack channel #meetup to organize and coordinate
  - Upcoming events
    - Documentation Working Group today at 2 PM Eastern today
    - SaltConfEU in June and looking for talks
  - Saltstack.community.com: coming soon! 
   - a landing page, a single place where you can see everything, 
   - Live site date is TBD
  - Anyone who attends the Open Hour we will enter you into a raffle to win a free ticket to SaltConfUS/SaltConfEU
  - GitHub Org: all org members to enable 2FA
   - Invited Working Group members not removing access at this time
## Topics Covered in depth
### Symlinks 
David Murphy: Live as of 9:30 AM US Mountain Community Release pin to latest, pin to major, etc. pin to major release and then you will get the point released. RedHat and Amazon RPMs for major version 3000 it should operate as it did prior to the version change.
### Triage Process 
Megan Wilhite
  - highlights: 
   - Weekly rotational basis, per Core team member 
   - review the new issues, daily
   - check the information on the issue i.e. Salt version, necessary steps to reproduce, log data, etc.
   - check for duplicate issues or similar issues to link and/or close 
   - analyze the issue: feature/bug, apply all appropriate labels
    - [documentation](https://docs.saltstack.com/en/latest/topics/development/labels.html#priority) for labels currently being updated as per [SEP 18](https://github.com/saltstack/salt-enhancement-proposals/pull/24) 
    - PR will be generated and generally available next week on Thursday. 
   - Replicate/reproduce/ confirm bugs 
   - Critical issues are things like salt won't start and it needs more definition and hoping to get that definition in the documentation. We are aware of some holes and want to iterate on this and make it better, and more visible.
   - Inconsistent labels: updating the documentation and do a re-training on the Core Team to address this

### Point Release of 3000.1 
 - short list of tickets and PRs in a [project board](https://github.com/saltstack/salt/projects/8) will update with link, today
 - labeled 3000.1
 - completed list by Monday 2020-02-24 

### Salt 3000.1 dates 
    - Feb 24 finalized list
    - Mar 9 fixes done, merged
    - Mar 12 packaging done
    - Mar 15 testing completed
    - Mar 17 Point Release is live
    - looking forward for Sodium dates
     - May 6 Feature merge freeze
     - May 12 RC for Sodium
    
### Community Qs
  - PRs passing tests - Sage and Dwoz will look into it
  - Many PRs may have passing test, but only talking about the point release - looking ahead please see the timeline beyond the point release
  - Need help with tests, we are engaging individually so reach out to Sage, Cassandra, Moe, or any one on the Core team we will do a Test Clinic
  - Salt Black, first merge for Sodium and will need PR author's attention, but we don't have a specific date, yet will announce it when we do (Wayne)
    - All PR authors we can keep you posted and will keep communication going as we get closer to merging Salt Black
  - Py Test (Pedro) get black in first into Sodium and then then 3 PRs on PyTest, first switching to pytest, plain asserts ( unit test doesn't need to do this), example and some changes for pytest, tests for modules --> master branch - outside of that working on other things such as: request to test custom modules outside of salt code base, move to pytest will simplify, and other code to facilitate that, when that will go into master is TBD - functional tests - in the roadmap but not in a PR yet, researching and we want to switch to functional testing in the future, moving away from integration testing  and test as needed and broaden functional testing, may cause to rewrite integration tests, but when that is still TBD, not the first iteration of pytest 

  - [https://github.com/saltstack/salt/pull/55914](55914) make it early in Sodium, yes (Sage put it into the project and labeled it) assigned to Joe Eacott, Sage to follow up as it may need reassignment
  - write down the sequence of Black and PyTest - Cassandra, Pedro, Wayne to follow up
  - SEP for master to not run as root - in progress
  - Pycrpto changing to Pycryptodome - in progress
  - Python cryptography backend, priority and when is TBD
  - if we stop support on Python 2 then we can move towards more cryptography
  - Native minions (Networking) in the works and in testing, can dive deeper later and get community engagement
  - Future topic: formulas as second line integration test to validate master - Cassandra will follow up


# 2020-02-27
## Agenda:
- Community news & events
- Upcoming communication preference survey
- Selecting a shared agenda & summary tool for Open Hours
- Stale bot triage & staling timeframe
- Move to GitLab overview from Tom
- Community feedback follow-ups & open conversation
##  Housekeeping
  - The Hacks Podcasts <link>
  - Events: Denver Meetup Mar 2, Chicago??
  - SecOps Days - day or evening Moe and Cassandra heading it up
  - Next week Core team will be release planning and so the weekly meeting will be abbreviated
  - communication, survey Cassandra will send, very short, toolkit
  - meta open hours agendas, monthly office hour and wanted something more frequent, looking for more improvements,
    - access to the agenda to add and comment - live doc
    - videos are great, but meeting minutes or a summary, Google docs link, GitHub wiki, and community landing page
     - read the summaries - final document
     - bot to grab agenda items (idea)

## Topics cover in depth
### GitLab
Thomas Hatch
  - internally moving to GitLab for many reasons
    - CICD and managing groups of projects
  - it felt natural to move pop before they start to get more traction
  - pop, heist, idem, popbuild, etc. etc.
  - Can use your GH creds to log into GL
  - Tooling is a huge benefit internally
  - This shouldn't a burden to the community
  - Linux kernal is not developed on GitHub and so therefore not all open source is developed on github
  - **Salt and the like will never be moved to GitLab**
  - components of Salt to be more stand alone and those will be on GitLab
  - deprecate some Salt code to make it easier and lighter, but not moving to Gitlab
  - extend the pop projects they do not have use GitHub or GitLab, i.e. tar would like those published to pypy

### Stale bot
- several comments, not so much ideas or suggestions
- Sage suggested to move the trigger date by 15 or 30 days
- One comment suggested 90 
    - Sage will pull statics such as average lead time for triage, how many go stale now, lead time on tickets such as `Pending Discussion` or `Info Needed`
- Open to other automation such as follow-up bot, slack integration, notice when submitting a PR explaining the process and lead time, Sage will take action on ideas and make them visible in the next week

### Forward thinking
  - formulas looking at Mar 12
  - test clinic when TBD
  - triage process changes when TBD