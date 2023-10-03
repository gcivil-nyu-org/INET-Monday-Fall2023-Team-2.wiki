# High Level Context Diagram

![High Level Context Diagram](https://github.com/gcivil-nyu-org/INET-Monday-Fall2023-Team-2/assets/108762244/a928a3f0-a900-463d-a508-e3fff6aba66a)

# User Personas

## User

The primary users of the application will be NYU students who are eager to try new activities with new friends, find people with mutual hobbies, or even body double for simple chores. Users can create and maintain their own profile, create posts to find companions for activities, browse through others' posts in the home feed and discovery page, comment and interact with posts, and chat with other users. 

## Administrator

Administrators play a pivotal role in maintaining the safety and security of the platform. They are responsible for overseeing user interactions and managing the content within the app to ensure a safe, respectful, and positive user experience. Admins have the authority to take necessary actions such as removing offensive posts, issuing warnings, or even banning users who violate the app's policies and guidelines. One of Sybmi's primary goals is to cultivate a community where users feel safe to share their interests, connect with others, and participate in various activities without fear of harassment or negativity, and Administrators protect this goal.

# Epics

## Epic 1: User Account & Profile Management
### User Story 1.1
As a new user, I want to register so that I can create an account and use the app.  

**Acceptance Criteria**:
- Users can enter their details (NYU email, password) to create a new account.
- Users receive confirmation upon successful registration.
- Registered users can log in immediately after registration.
- Users can receive a message if an account already exists with that NYU email, prompting them to login or reset their password.

### User Story 1.2
As an existing user, I want to log in so that I can access my account and use the app.

**Acceptance Criteria**:
- Users can log in using their NYU email.
- Users receive an error message for incorrect email or password.
- Users can access the app’s features upon successful login.

### User Story 1.3
As a user, I want to reset my password in case I forget it.

**Acceptance Criteria**:
- Users can request a password reset.
- Users receive a password reset link to their NYU email.
- Users can create a new password using the reset link.

### User Story 1.4
As a user, I want to change my password.

**Acceptance Criteria**:
- Users can click to change their password from the Settings section in their Profile page.
- Users can enter a new password.
- Users log in using this new password immediately.

### User Story 1.5
As a user, I want to delete my account.

**Acceptance Criteria**:
- Users can request from the Settings section in their Profile page that their account be deleted.
- The deleted profile and its posts are immediately removed from the application.
- The NYU email of the user that deleted their account can now be used to create a new account.

### User Story 1.6
As a user, I want to manage my account settings so that I can customize my experience with the application.

**Acceptance Criteria**:
- Users can manage notification settings.
- Users can request to delete their account.
- Users can request to change their password.

### User Story 1.7
As a user, I want to set up and edit the public profile associated with my account so that I can share my interests and preferences with other users.

**Acceptance Criteria**:
- Users can add profile details such as name, major, pronouns, and interested tags upon account creation.
- Users can click a button to modify profile details at any time.
- Users can click a button to save profile modifications.
- Profile modifications are updated and immediately visible to all users.
- Other users can view a user's profile by clicking on their name, tag, or icon (depending on the feature they are interacting with).

### User Story 1.8
As a user, I want to manage my connections so that I can build and monitor the social circle I have establish within the app.

**Acceptance Criteria**:
- Users can view all of their connections and click to view user profiles of their connections.
- Users can remove connections.

## Epic 2: Post Creation & Management
### User Story 2.1
As a user, I want to create a post so that I can find buddies to learn new skills or accomplish tasks together.

**Acceptance Criteria**:
- Users can enter post details such as activity title, description, tags, location, and time.
- Users receive confirmation upon successful post creation.
- The post appears on the poster's home page feed and their profile page.
- The post is visible to other users through the Home or Discovery pages.

### User Story 2.2
As a user, I want to edit my post so that I can update information or correct errors.

**Acceptance Criteria**:
- Users can modify the details of their existing posts.
- Users receive confirmation upon successful post modification.
- Modified post details are updated immediately for other users to view.

### User Story 2.3
As a user, I want to archive my post when it is no longer relevant or needed.

**Acceptance Criteria**:
- Users can archive their existing posts.
- Users receive confirmation upon successful post archival.
- The post is visible to only the poster in the Archive section of the poster's profile page.
- The post is removed immediately from the discovery and home pages of other users.

### User Story 2.4
As a user, I want to delete my post.

**Acceptance Criteria**:
- Users can delete their existing posts.
- Users receive confirmation upon successful post deletion.
- The post is removed immediately from the discovery and home pages of other users.

## Epic 3: Discovery & Exploration
### User Story 3.1
As a user, I want to scroll through posts on my Discovery page so that I can find and search for interesting activities and potential buddies.

**Acceptance Criteria**:
- Users can view a feed of posts on their discovery page.
- Users' Discovery feed will be generated based on profile information (tags, major, etc).
- Posts are displayed with relevant details such as activity, location, time, and user.

### User Story 3.2
As a user, I want to explore tags on my Discovery page so that I can discover new things that might surprise me.

**Acceptance Criteria**:
- Users can view suggested tags to explore above their Discovery feed.
- Users can click on a tag to see a Discovery feed filtered by that tag.
- Users can click a back arrow in the top left to go back to the main Discovery feed.

### User Story 3.3
As a user, I want to search and filter the Discovery page so that I can view posts in a more tailored way.

**Acceptance Criteria**:
- Users can search for posts by relevant tags, activities, locations, times, and users.
- Users can filter their Discovery feed by tags and poster details.
- Filter changes are applied immediately to the Discovery page.

## Epic 4: User Interaction & Connection
### User Story 4.1
As a user, I want to send and receive private messages to and from other users so that we can chat and coordinate activities.

**Acceptance Criteria**:
- Users can send and receive private messages.
- Users receive notifications for new messages.
- Chats are saved and can be viewed at any time in the Chats page.

### User Story 4.2
As a user, I want to connect with other students so that I can see their posts and become friends with them.

**Acceptance Criteria**:
- Users can send connection requests to post creators.
- Users receive notifications for incoming connection requests.
- Users can accept or decline connection requests.
- Users can view their own connections on their Profile page.
- Posts from other users that a user is connected with show up on the Home page feed.
- When a user types '@' in a post description or comment, connected users' names show as suggestions.

### User Story 4.3
As a user, I want to be able to interact with a poster and other users through a post's comment section.

**Acceptance Criteria**:
- Users can write and post comments on posts.
- Users can edit their own comments on posts.
- Users can delete their own comments from posts.
- Users can mention users in comments.

### User Story 4.4
As a user, I want to receive notifications so that I am updated on interactions related to me.

**Acceptance Criteria**:
- Users receive notifications for new messages, connections, and mentions in comments, etc.
- Users can click on the notification to be taken to the relevant page, post, or comment.

## Epic 5: User Experience & Safety
### User Story 5.1
As a user, I want to provide feedback on my experiences with the application so that issues can be resolved. 

**Acceptance Criteria**:
- User can submit general feedback from their Profile page. 
- User feedback is sent to administrators.

### User Story 5.2
As a user, I want to report inappropriate, harmful, or offensive content and users.

**Acceptance Criteria**:
- Users can report posts by clicking an icon that will appear in the post.
- Users can report comments by clicking an icon that will appear next to the comment.
- Users can report chats by clicking an icon that will appear in the chat details.
- Users can report other user profiles (not their own) by clicking on an icon that will appear at the bottom of the user's profile.

### User Story 5.3
As an administrator, I want to moderate posts and user interactions to ensure a safe and positive environment within the app.

**Acceptance Criteria**:
- Administrators can view and manage all posts and user interactions such as comments and chats.
- Administrators can take appropriate actions, such as deleting posts, comments, or suspending users.
- Administrators receive notifications for reported posts or interactions such as comments and chats.

### User Story 5.4
As an administrator, I want to manage user accounts and handle reports to maintain the integrity of the app.

**Acceptance Criteria**:
- Administrators can view and manage user accounts.
- Administrators can take appropriate actions such as deleting user accounts and banning that NYU email from the app.
- Administrators can communicate with users regarding reports and actions taken.

### User Story 5.5
As an administrator, I want to learn how users think about the application and personally address any issues they may have. 

**Acceptance Criteria** 
- Administrators can view user feedback.
- Administrators can respond by professionally emailing users about their experiences and offering solutions.


<br>

### Note 

Each user story’s acceptance criteria are crucial in defining the expected outcome and ensuring that the development team and stakeholders (our professor & TA in this case 😄) have a mutual understanding of what is to be developed. **These should be refined and detailed further during the backlog refinement and sprint planning phases of the project.**