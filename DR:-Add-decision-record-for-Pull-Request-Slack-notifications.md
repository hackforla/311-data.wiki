This is a record in the [Decision Records on Solutions Adopted](https://github.com/hackforla/311-data/wiki/Decision-Records-on-Solutions-Adopted).

### Issue
[#1665](https://github.com/hackforla/311-data/issues/1665)

### Problem Statement
We wanted to set up Github Pull Request (PR) notifications for Slack, in order for our team to stay up to date on new tickets and the progress of existing tickets. The initial problem statement is the lack of a streamlined approach to stay informed about Github pull request updates. Without real-time notifications, this may result in issues such as delays in PR reviews, lack of visibility on ticket progress, which in turn causes bottlenecks in development and releases.


### Potential Solution

Setting up Github Pull Request notifications on Slack resolves these issues mentioned in the initial problem statement. 

#### The Rule
Keeping the team up to date on pull requests motivates this need for this Slack feature. The PR notifications are set to run every week for a more streamlined approach on updates. This cadence provides a regular touchpoint for the team to review code, identify blockers, and improve collaboration overall.

For open pull requests, developers are expected to provide an initial review before the lead provides their review. This rule ensures that code is peer-reviewed first, promoting collaboration, feedback, and reduced burden on the lead.

#### Notification Schedule

The scheduled reminders are set up on the [311 Data Team's Scheduled Reminders page on Github](https://github.com/orgs/hackforla/teams/311-data-write/settings/reminders/), configured to push updates to Slack when any new pull requests emerge. This specific scheduled reminder is set to push daily notifications anytime between 9 AM to 9 PM PST throughout the week. These Github notifications are delivered to the `#311-data-engineering` channel on Slack, reaching the targeted audience of developers and reviewers.

#### Notification Details
Notifications are sent to Slack for the following: pull requests that require review requests, and reminders to PR authors after one review is completed.

 The following pull requests are **not** included in the notification schedule: requests that are in draft mode and requests that already have 2 or more approvals.

### Feasibility Determination

The setup for Github Pull Request notifications for Slack is highly feasible, requiring minimal configuration and maintenance. Github natively supported scheduled reminders for teams, and offers Slack integration without any third-party tools. The ease of implementation and maintenance is outlined on Github's Documentation: [Creating a scheduled reminder for a team](https://docs.github.com/en/organizations/organizing-members-into-teams/managing-scheduled-reminders-for-your-team#creating-a-scheduled-reminder-for-a-team).

--- 
This page is part of the [Decision Record](https://github.com/hackforla/311-data/wiki/Decision-Records) section of the wiki

