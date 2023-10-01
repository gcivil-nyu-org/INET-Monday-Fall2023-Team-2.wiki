# High Level Context Diagram

![High Level Context Diagram](https://github.com/gcivil-nyu-org/INET-Monday-Fall2023-Team-2/assets/108762244/a928a3f0-a900-463d-a508-e3fff6aba66a)

# User Personas

## User

The primary users of the application will be NYU students who are eager to try new activities with new friends, find people with mutual hobbies, or even body double for simple chores. Users can create and maintain their own profile, create posts to find companions for activities, browse through others' posts in the home feed and discovery page, comment and interact with posts, and chat with other users. 

## Administrator

Administrators play a pivotal role in maintaining the safety and security of the platform. They are responsible for overseeing user interactions and managing the content within the app to ensure a safe, respectful, and positive user experience. Admins have the authority to take necessary actions such as removing offensive posts, issuing warnings, or even banning users who violate the app's policies and guidelines. One of Sybmi's primary goals is to cultivate a community where users feel safe to share their interests, connect with others, and participate in various activities without fear of harassment or negativity, and Administrators protect this goal.

# Epics

## Epic 1: User Account Management
### User Story 1.1
As a new user, I want to register so that I can create an account and use the app.  

**Acceptance Criteria**:
- Users can enter their details (i.e. NYU emails) to create a new account.
- Users receive confirmation upon successful registration.
- Registered users can log in immediately after registration.

### User Story 1.2
As an existing user, I want to log in so that I can access my account and use the app.

**Acceptance Criteria**:
- Users can log in using their NYU email IDs.
- Users receive an error message for invalid/non-existent email IDs.
- Users can access the app’s features upon successful login.

### User Story 1.3
As a user, I want to reset my password in case I forget it.

**Acceptance Criteria**:
- Users can request a password reset.
- Users receive a password reset link via email.
- Users can create a new password using the reset link.

## Epic 2: Post Creation and Management
### User Story 2.1
As a user, I want to create a post so that I can find buddies to learn new skills or accomplish tasks together.

**Acceptance Criteria**:
- Users can enter post details such as activity, location, and time.
- Users receive confirmation upon successful post creation.
- The post is visible to other users on their discovery page.

### User Story 2.2
As a user, I want to edit my post so that I can update information or correct errors.

**Acceptance Criteria**:
- Users can modify the details of their existing posts.
- Users receive confirmation upon successful post modification.
- Modified post details are updated immediately for other users to view.

### User Story 2.3
As a user, I want to delete my post when it is no longer relevant or needed.

**Acceptance Criteria**:
- Users can delete their existing posts.
- Users receive confirmation upon successful post deletion.
- The post is removed immediately from the discovery page of other users.

## Epic 3: Discovery and Connection
### User Story 3.1
As a user, I want to view posts on my discovery page so that I can find interesting activities and potential buddies.

**Acceptance Criteria**:
- Users can view a list of posts on their discovery page.
- Posts are displayed with relevant details such as activity, location, time, and user.

### User Story 3.2
As a user, I want to connect with other students so that we can meet up and participate in activities together.

**Acceptance Criteria**:
- Users can send connection requests to post creators.
- Users receive notifications for incoming connection requests.
- Users can accept or decline connection requests.

## Epic 4: User Interaction and Communication
### User Story 4.1
As a user, I want to send private messages to other users so that I can communicate and coordinate activities.

**Acceptance Criteria**:
- Users can send and receive private messages.
- Users receive notifications for new messages.
- Conversations are saved and can be viewed later.

### User Story 4.2
As a user, I want to receive notifications about new messages and connections so that I am updated on interactions related to me.

**Acceptance Criteria**:
- Users receive notifications for new messages, connections, and other relevant activities.
- Users can access the related feature directly from the notification.
- Users can customize notification settings.

## Epic 5: Admin Moderation and Management
### User Story 5.1
As an administrator, I want to moderate posts and user interactions to ensure a safe and positive environment within the app.

**Acceptance Criteria**:
- Administrators can view and manage all posts and user interactions.
- Administrators can take appropriate actions, such as deleting posts or suspending users.
- Administrators receive notifications for reported posts or interactions.

### User Story 5.2
As an administrator, I want to manage user accounts and handle reports to maintain the integrity of the app.

**Acceptance Criteria**:
- Administrators can view and manage user accounts.
- Administrators can handle user reports and take appropriate actions.
- Administrators can communicate with users regarding reports and actions taken.

### User Story 5.3
As a user, I want to provide feedback of my experience of the system for better user experience in the future. 

**Acceptance Criteria**:
- User can write their feedbacks on their experience and send to administrators 
- User can receive response from administrators on their report

### User Story 5.4 
As an administrator, I want to learn how users think about my system and the corresponding improvement area
- Administrator can view users feedbacks and their experiences
- Administrator can respond by initiating a chat with users to understand more about their experience

**Acceptance Criteria

## Epic 6: User Profile and Preferences
### User Story 6.1
As a user, I want to set up and edit my profile so that I can share my interests and preferences with other users.

**Acceptance Criteria**:
- Users can add and modify profile details such as name, interests, and preferences.
- Users can view other users’ profiles.
- Profile changes are saved and updated immediately.

### User Story 6.2
As a user, I want to set my preferences for the discovery page so that I can view posts that are relevant to my interests.

**Acceptance Criteria**:
- Users can set and modify their preferences for the discovery page.
- The discovery page displays posts based on user preferences.
- Preference changes are applied immediately to the discovery page.


<br>

### Note 

Each user story’s acceptance criteria are crucial in defining the expected outcome and ensuring that the development team and stakeholders (our professor & TA in this case 😄) have a mutual understanding of what is to be developed. **These should be refined and detailed further during the backlog refinement and sprint planning phases of the project.**