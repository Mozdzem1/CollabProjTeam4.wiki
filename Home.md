# Welcome to the Re-SERVD Volunteer Features Wiki!

## Proposed Project Name
Re-SERVD

## Problem To Be Solved
We want to make SERVD a functional website where students can sign up for events that organizations will post there. Currently, volunteers can only view events and not RSVP or bookmark them. Also, students cannot make volunteer accounts; only organizations can make accounts that can post events. Another issue is that organizations cannot post waivers for volunteers to fill out for an event, and there needs to be a way for student volunteers to electronically send a waiver back to an organization before they participate in an event. 

## Objectives 
There is a lot of functionality that we will implement.  One objective is allowing students to register for events through the website.  There will be an interface where students can view events, possibly through a filter, and register for an event simply by clicking on the event and hitting register.  Another objective is the ability for organizations to upload waivers for their events and users would have the ability to complete these waivers.  Organizations should either have the ability to upload a waiver that a student could print out and bring with them to the event or a link to their website where the user could fill it out online and submit it through the organization.  Users should also be see events they have signed up for and whether the waiver is completed for that event, which they could view on their own profile.  Additionally, they will be able to see past events that an organization has held, which they can view on the organization’s page.  Organizations need to see how their past events performed (how many people signed up, how many actually attended, etc.), which would be on the organization’s view of their organization page.  The organization also needs to see who is coming to any future events and if those people have completed their waivers.  This will be available on the organization-view of the event.  Additionally, the GUI of the website needs much improvement, which we can do by changing the CSS that the website relies on.

## Project Description And Value It Will Add
Our commitments to SERVD will add functions that will enable volunteers to sign up for events, favorite organizations and events, listing events that the student has been involved with, and get email notifications for events. The value that these features will add is to make SERVD usable by the campus community and integrated into the TCNJ network of student applications. 

## Social, Economical, and Real-World Issues To Be Addressed
### Social
In order for the SERVD system to provide value it will need to build organization awareness, generate committed volunteers, and transform volunteers into repeat volunteers. SERVD will build organization awareness by providing a platform in which an organization can provide details about itself as well as details and requirements about its events. SERVD makes no attempt to transform one-time volunteers into repeating volunteers. We will tackle this issue by beginning to implement a notification system that could be capable of informing volunteers of events that they have previously signed up for needing volunteers again. We will begin to implement this notification system by tackling the issue of non-comitale volunteers. These are volunteers who expressed interest in an event but do not show up either due to lack of diligence or forgetfulness. The notification system will email these students reminding them of the event and the organization's need for help.

### Economic
In order for the SERVD system to provide value it will need to overcome economic hurdles such as a lack of funding for system maintenance and cost of transportation to an event. We are handling the issue of cost of maintaining the system in two parts. First, we are thoroughly documenting our work so that the time invested in maintenance is lessened. Second, we are developing the system iteratively so that each iteration is a functioning product, allowing it to be developed further when support becomes available or used as is. The second major economic issue we identified was volunteers will need to know what sort of transportation is required to get to the event. We are providing an attribute on the students profile to indicate what sort of transportation they are comfortable with walking, car, bus. Collecting this information would allow the system to be further developed in the future allowing volunteers to filter results based on their preferences.

### Real-World
SERVD will need to be easy to access and user friendly so that students will want to volunteer for events due to ease of signing up. We also need to make sure that only students can sign up for these events so that unwanted people do not show up to any of the organizations’ events. 

## Stakeholders’ Feedback
* Do a head count for the amount of students signed up for an event
* Provide information on what events students have signed up, and provide information as to what events students are interested in
* Keep student-profiles private
* Do not include phone number as an attribute of student profiles
* Generate a list for each event viewable by the organizations only, containing information about who has signed up for their event, and what their respective email is.
* Provide information about volunteers skill sets 

## Legal Issues
One legal issue we will have is to make sure that Re-SERVD is ADA compliant. This will address the Americans with Disabilities Act. This means that we have to make sure the website is able to be used by people with disabilities and to make sure that people with disabilities are not excluded from participating in any of the events offered on Re-SERVD. We can get more information about this from the Office of Disability Support Services at TCNJ.


## Use Case
![Use Case Diagram](https://github.com/Mozdzem1/CollabProjTeam4/blob/master/Use%20Case.png)
Represented in the diagram above is what the Volunteer can do inside the system.
## Use Case Descriptions
### Volunteer View Profile
* Actor: User
* Precondition: User is logged in
* Trigger: The user wants to view their profile
* Normal Scenario: 
  1. User clicks on My Profile Button
  2. Their profile page is loaded
* Exceptions: None
* Priority: Medium
* Open Issues: None
### Volunteer Edit Profile
* Actor: User
* Precondition: User is logged in
* Trigger: The user wants to edit their profile
* Normal Scenario: 
  1. User clicks on My Profile Button
  2. Their profile page is loaded
  3. User clicks on Edit Profile Button
  4. User edits profile information
  5. User clicks Save Button
  6. Their newly changed profile page is loaded
* Exceptions:
  * The information entered is invalid: Changes are not saved and user is still in edit mode. The information that was invalid is highlighted and a message is displayed as to why it is invalid
* Priority: Medium
* Open Issues:
  * What constitutes invalid information?


## Prototype Chart
![Prototype Chart Diagram](https://github.com/Mozdzem1/CollabProjTeam4/blob/master/Prototype%20Chart.png)
The diagram above shows the stages of prototyping for our project.