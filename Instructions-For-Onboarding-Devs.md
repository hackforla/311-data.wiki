# Description
These are instructions for how to how the developer lead or PM should onboard a new member to the 311 Data dev team. It will cover in greater detail what is provided on the [engineering onboard issue](https://github.com/hackforla/311-data/issues/1578).

# Outline
1. Tracking Onboarding
2. What to Prioritize
3. Checklist-Specific Tips

# Contents

### Tracking Onboarding

##### One Post Per Onboard
The onboarding tickets are our primary mechanism for tracking member onboarding. There are onboard tickets for each team, see R.1 to view the complete list. We onboard new members by using a re-usable markdown section, posted on the issue's original post (OP). This copied markdown serves as the checklist to be followed while processing the new member. As mentioned in the ticket's action items, please copy the needed markdown (see R.2) and re-post it as a new comment. To discourage lost progress, feel free to post the comment un-altered, frequently re-editing as needed. Please ensure that you provide the following information to the post:
- the current date in the YYYY-MM-DD format
- the member's full name

Note: The date is mostly used when the admin team needs to cross reference membership dates.

##### Actually Onboarding
In order to complete the onboarding process, you'll now need to complete the checklist by utilizing the links on the OP's `Resources/Instructions` section. When working through these with Bonnie, please move your windows into a split screen configuration, with the Resources on one side, and the new member's checklist on the other. See R.3 for a screen grab of an example of viewing the Resources and Checklist on the same screen.

##### Sharing Progress
The most important aspect of onboarding a new member is for them to receive a signal/feedback about their onboarding progress. It is strongly encouraged to send them a link to their onboarding post. This lets them stay informed on their onboarding progress, see R.4 for locating the comment's `Copy Link` dropdown menu item.

We can also encourage new members to participate in their onboarding by checking off boxes as they gain access to that resources (e.g. Slack Channels, Google Drive). In general, it's a good idea to have the member visually confirm they indeed have access to each of the items on their list.

---

### What to Prioritize

No matter what the order of the checklist at the time of reading this, the following items should be prioritized:

1. Ask for the member's gmail and Github handle
2. Add the member to the 311-Data and 311-Data write Teams (aka permissions groups)
3. Add the member as a Contributor to the 311-Data shared drive

You can't do anything without their gmail and github. They cannot check off their checklist without read/write permissions. They will not be able to access the roster without access to the shared drive.

---

### Checklist-Specific Tips

- Slack channel membership
  - Review R.6
    - typing `/invite` will pop up the invite action menu in slack
    - choose "Invite someone to this channel" and provide their name or email
- Adding members to the 311-Data Shared Drive
  - Review R.5
    - Finding Shared Drives in the GDrive interface (left red box)
    - Managing members (right red box)
  - You will be receive a warning when attempting to add the member
    - "<user> is external to Hack for LA, who owns the item..."
    - This is expected. Click, "Share Anyway"
  - Add a note
    - e.g. Welcome to 311 Data Project's dev team. You are now granted access to the shared drive.
- Add to Google calendar invites
  - Edit event > Guests > Add Guests
    - enter email
    - save event
  - Adding a new guest gives you an option to send invitation emails.
    - Gmail will send out invitation emails to _everybody_ no matter what.
    - This is expected and can't be helped.
- Adding member to the Roster
  - There is a dropdown section at the bottom of the copy/paste markdown section with the "Required Roster Fields" for devs
  - Bonnie really hates it when members accidentally add 1000 rows to the bottom of the spreadsheet (see R.7)
    - this can be avoided by adding a single row for each new expected member
  - Check for Public
    - Proceed to the relevant URL resource in the onboarding doc for this step
  - See R.8 to visually confirm they have completed this step
- Adding Member to Read/Write Teams
  - When it asks to confirm about each repo, you can safely click Confirm
  - We do this in order to provide the member with permissions for **all** repos associated with 311 Data
- Sharing Environment Variables
  - Check in with the PM Lead or Dev Lead
  - We have just been passing this around via direct messages
  - Not terribly important for Mapbox
  - Please do not commit the Github personal access token (members should not need this for the Quickstart section)

# Resources

### R.1: Related Onboarding Links
- Developers: https://github.com/hackforla/311-data/issues/1578
- UI/UX Designers: https://github.com/hackforla/311-data/issues/1580
- UX Researchers: (TODO)
- Product Managers: https://github.com/hackforla/311-data/issues/1561

### R.2 Example Copy/Paste Markdown


<details><summary>Click to see example of copy/paste markdown</summary>
<p>

```
#### Onboard: YYYY-MM-DD <name>
- [ ] Slack channel membership
 - [ ] Google Drive
   - [ ] Add to drive as Contributor
- [ ] Add to Google calendar invites
   - [ ] Wednesday All-Team meeting
- [ ] [Roster](https://docs.google.com/spreadsheets/d/1OsLDl7Ciwj7WjtzbgDz38g4kpOMNlUhdjlgzQxtQTvM/edit#gid=0)
  - [ ] Send link
  - [ ] Team member adds themselves
  - [ ] Check for Public
- [ ] GitHub
     - [ ] Add to write team
     - [ ] Add to read team
     - [ ] Confirm that their name is on their Github 
- [ ] Bookmark [Engineering Agenda Issue](https://github.com/hackforla/311-data/issues/1720)
- [ ] Visit [Open Github Issues](https://github.com/hackforla/311-data/issues?q=is%3Aopen+is%3Aissue+label%3A%22Role%3A+Frontend%22+no%3Aassignee+-label%3ADependency+-label%3Adraft+-label%3AEpic)
- [ ] Update team page on Wiki
- [ ] Share Tokens and Environment Variables
- [ ] Complete 311-Data repo [Quickstart](https://github.com/hackforla/311-data?tab=readme-ov-file#quick-start)


<details><summary>Roster Required Fields</summary>
<p>


- Status: Active (required)
- Role: whatever name you'd like, but Fullstack Dev is good for consistency (required)
- Dashboard: M (I think it means member? required)
- email: required
- number/texting: optional
- Slack Name: required
- SlackID: required (click your slack picture > ellipses > copy member id)
- everything else: optional

<img src="https://github.com/hackforla/311-data/assets/6414668/45fc1596-ef3d-4aa5-a586-495e5eb1df58" width="254">

</p>
</details> 
```


</p>
</details> 


### R.3 Split Screen Configuration


<details><summary>Click to see screenshot of split screen configuration</summary>
<p>

![split-screen-onboard](https://github.com/user-attachments/assets/39ecd619-e831-417f-af4e-096d73eaed29)


</p>
</details> 

### R.4 Copying A Comment URL

<details><summary>Click to see screenshot of copy url dropdown menu</summary>
<p>

![image](https://github.com/user-attachments/assets/0a5e08dc-2dc6-46d5-bcf0-6d262b8a560a)

</p>
</details>

### R.5 GDrive Shared Drive


<details><summary>Click to see screenshot of Managing the Shared 311 Data Drive </summary>
<p>

![image](https://github.com/user-attachments/assets/60960d3d-c8c3-4239-a718-74b1e55495b6)

</p>
</details>

### R.6 Inviting to Slack Channels via Slash Action

<details><summary>Click to see screenshot of Slack Slash Actions</summary>
<p>

![image](https://github.com/user-attachments/assets/cffc3dca-ff0d-4d2f-94b2-833bc7469287)

</p>
</details>

### R.7 Adding New Rows to the Roster

<details><summary>Click to see screenshot of the Add Rows button</summary>
<p>

Please simply add 1 row for the new member to avoid having to prune 1000 empty rows
![image](https://github.com/user-attachments/assets/f5ca9a8b-854d-45bb-81ba-04ec1129a6c1)

</p>
</details>

### R.8 Checking For Public on the People Page

<details><summary>Click to see screenshot of Checking Public on People Page</summary>
<p>

![image](https://github.com/user-attachments/assets/dfb7c9b0-627a-4ca8-a120-07e5283e7895)

</p>
</details>



### For Editors

```
<details><summary>Click to see screenshot of ___ </summary>
<p>

Put Something Here

</p>
</details>
```