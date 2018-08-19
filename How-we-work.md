We primarily rely on politeness, mutual respect, and open communication.

We have extremely limited time, and we're trying something simple but important. We'd love to use your thoughts, skills and time, but we have to be really focused on getting the simple thing going.

All the data and code we use is public and open. If you'd like to do something that doesn't fit under the current scope of this project, you're strongly encouraged to [use our data or even fork the software](Project-Resources) and try your different take on what we're doing. We can only benefit from diverse thought and approaches. At the same time, we are going to be [conservative in tech choices and pragmatic in implementation](#approach).

Governance
----------

This project is managed under the [benevolent dictator model](http://oss-watch.ac.uk/resources/benevolentdictatorgovernancemodel)

JD Bothma is the project lead.

Your input is valued, and we encourage you to [get in touch](#communication).

If you'd like to take this in a different direction, we encourage you to [fork any code and use any of the data we use](Project-Resources), which is all open.

Methodology
-----------

We ascribe to the [Agile Manifesto](http://agilemanifesto.org/) and the [Agile Principles](http://agilemanifesto.org/principles.html)

We use the [Scrum methodology](https://www.scrumalliance.org/learn-about-scrum/the-scrum-guide) with [some amendments](How-we-use-scrum). Shortly, what this means is the Product Owner adds items to, and prioritises items in, the backlog. While this is open source and anyone can work on anything, things are most-likely to get attention and get merged if the backlog is respected. But it's advised to familiarise yourself with Scrum and how we use it.

We use this [Trello board as our Sprint Board](https://trello.com/b/9TVRB4gb/public-people)

**The Product Owner** is JD Bothma

**We hold Retrospectives once a month.** While we do not make sprint commitments, we will review what was attempted and achieved since the previous retrospective.

Communication
-------------

We primarily rely on politeness, mutual respect, and open communication.

Communications in this project are public and world-viewable by default.

We primarily use the #public-people channel which is accessible via both the [ZATech](https://zatech.github.io/) and [Code4Africa](https://docs.google.com/forms/d/e/1FAIpQLScBPmaH71EuV3HTw-4KSB6x-Xs-6Euf3baSfsMt1wi8n9adkA/viewform) Slack workspaces.

Direct messages in slack will be directed to #public-people unless you indicate that you'd like to have a private discussion.

Decisions made privately must be documented in #tech-for-good unless it relates to something personal and private.

To get in touch before you join us on Slack, please email public.people.project@gmail.com.

Some tips:

- Don’t try to win arguments based on your superior skill or experience
  - Saying “trust me, I know this” or “a developer in this field would understand”, or “You don’t understand” attacks the other person’s ability, without actually contributing an argument with merit. Thereby you won’t convince them of anything.
  - If you believe the other person doesn’t understand your argument, ask them. E.g. “I just want to make sure we’re on the same page - you understand that I’m talking about the number of times we’d have to do X if we take this approach? I believe this is going to result in an experience like Y when the user does Z. Do you agree?”
  - The onus is on you to ensure someone understands you. If you suspect they don’t understand, it’s wise to ask them questions to see what they do and don’t understand before throwing unguided assertions at them that might not relate to their mental model of the problem.

Approach
--------

- This is a civic tech project with a serious goal. It is not an opportunity to try new tech. We're happy if you learn something while working on this, but be careful not to let a desire to try specific tech distract from the project's goal.
- We are conservative in tech choices
  - we prefer staying a minor version or two behind bleeding edge (See Semantic Versioning)
  - we think two or three times about bring in another piece of technology
  - we try our hardest not to invent things here. People with more time have probably solved everything we need. Invention is risky and we need to manage our risks
- We are pragmatic in implementation
  - if we truly provide value, we can get away with something that is slower or uglier than what we might strive for if we were trying to compete with something that is primarily intended for leisure or entertainment, like instagram
- We are focusing on supporting Journalists right now, while we'd like the tool to be accessible to everyone
- We are very careful about what new features we add - it's much better to get a basic site working and understand users' needs based on that, than to get distracted with other exciting ideas before we have anyone to test them on.
- We do not put TODOs into code. We have a project-level Scrum Board which gives us an overview of end-to-end user stories and how their priorities relate to one another. Since we have this, TODOs just clutter code.
- We do not leave commented out code in master branches. We can leave alternate implementation options in well-named branches so we can return to them if the approach we merge doesn't work out as we'd like. Since we have a powerful version control system, commented code just clutters the code we actually need to read.

Resources
---------

This was based on the following resources:

- [Best Practices for Maintainers](https://opensource.guide/best-practices/) Open Source Guides
- [Leadership and Governance](https://opensource.guide/leadership-and-governance/) Open Source Guides
- [An Open Source Etiquette Guidebook](https://css-tricks.com/open-source-etiquette-guidebook/) CSS-Tricks
- Video [How Open Source Projects Survive Poisonous People (And You Can Too)](https://www.youtube.com/watch?v=Q52kFL8zVoM) Google Tech Talks