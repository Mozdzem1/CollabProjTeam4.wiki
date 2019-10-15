# **Volunteer View Profile**
Actor: User
Precondition: User is logged in
Trigger: The user wants to view their profile
Normal Scenario: 
1. User clicks on My Profile Button
2. Their profile page is loaded
Exceptions: None
Priority: Medium
Open Issues: None

# **Volunteer Edit Profile**
Actor: User
Precondition: User is logged in
Trigger: The user wants to edit their profile
Normal Scenario: 
1. User clicks on My Profile Button
2. Their profile page is loaded
3. User clicks on Edit Profile Button
4. User edits profile information
5. User clicks Save Button
6. Their newly changed profile page is loaded
Exceptions:
* The information entered is invalid: Changes are not saved and user is still in edit mode. The information that was invalid is highlighted and a message is displayed as to why it is invalid
Priority: Medium
Open Issues:
* What constitutes invalid information?

# **View Event**
Actor: User
Precondition: User is logged in
Trigger: The user wants to view an event
Normal Scenario: 
1. User clicks on an event
2. The event page is loaded
Exceptions: None
Priority: High
Open Issues: None

# **Sign Up for Event**
Actor: User
Precondition: User is logged in
Trigger: The user wants to sign up for an event
Normal Scenario: 
1. User clicks on an event
2. The event page is loaded
3. User clicks on Sign Up Button
4. Confirmation message pops up stating “Confirm Sign Up”
5. User clicks Yes button
6. Thank you message is displayed
7. User is taken to a page where their upcoming events are displayed 
Exceptions:
* The user says no on the confirmation screen: The event page remains loaded, the user is not signed up for the event
Priority: High
Open Issues:
* Where is the page that displays pending events (Profile or seperate)

# **Favorite Event**
Actor: User
Precondition: User is logged in
Trigger: The user wants to favorite an event
Normal Scenario: 
1. User clicks on an event
2. The event page is loaded
3. User clicks on Favorite Button
4. A symbol appears next to the event
Exceptions:
* The event is already favorited: The event is unfavorited, and the symbol disappears
Priority: Low
Open Issues:
* What symbol should be used (Star, heart, other)

# **Favorite Organization**
Actor: User
Precondition: User is logged in
Trigger: The user wants to favorite an organization and be notified when they post events
Normal Scenario: 
1. User clicks on an organization
2. The organization’s page is loaded
3. User clicks on Favorite Button
4. Message pops up stating that they will receive emails when this organization posts an event, and asks for confirmation
5. User clicks yes 
6. A symbol appears next to the organization
Exceptions:
* The organization is already favorited: The organization is unfavorited, and the symbol disappears
Priority: Medium
Open Issues:
* What symbol should be used (Star, heart, other)


