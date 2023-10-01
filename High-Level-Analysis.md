## High Level Context Diagram


## User Personas

### Students

The primary users of the application will be students who are eager to foster new social connections, form study groups, collaborate of mutual hobbies, or even those new to the university and looking to integrate quickly. Users can create and maintain their own profile, create posts to find companions for activities, browse through the discovery post feed, respond to a post to connect with others, and chat with each others. 

### Administrators

Administrators or Moderators play a pivotal role in maintaining the equilibrium of the platform. They are responsible for overseeing user interactions and managing the content within the app to ensure a safe, respectful, and positive user experience. The administrators are typically tasked with monitoring user activities, moderating posts, and resolving any conflicts or issues that arise among users. They need to be vigilant and proactive in addressing any inappropriate content or behavior to maintain a conducive and harmonious environment. They often have the authority to take necessary actions such as removing offensive posts, issuing warnings, or even banning users who violate the app's policies and guidelines. One of their primary goals is to cultivate a community where users feel safe to share their interests, connect with others, and participate in various activities without fear of harassment or negativity.

## Epics

### Epic 1: User Account Management
- **User Story 1.1**: As a new user, I want to register so that I can create an account and use the app.
  - **Acceptance Criteria**:
    - Users can enter their details (i.e. NYU emails) to create a new account.
    - Users receive confirmation upon successful registration.
    - Registered users can log in immediately after registration.

- **User Story 1.2**: As an existing user, I want to log in so that I can access my account and use the app.
  - **Acceptance Criteria**:
    - Users can log in using their NYU email IDs.
    - Users receive an error message for invalid/non-existent email IDs.
    - Users can access the app’s features upon successful login.

- **User Story 1.3**: As a user, I want to reset my password in case I forget it.
  - **Acceptance Criteria**:
    - Users can request a password reset.
    - Users receive a password reset link via email.
    - Users can create a new password using the reset link.

### Epic 2: Post Creation and Management
- **User Story 2.1**: As a user, I want to create a post so that I can find buddies to learn new skills or accomplish tasks together.
  - **Acceptance Criteria**:
    - Users can enter post details such as activity, location, and time.
    - Users receive confirmation upon successful post creation.
    - The post is visible to other users on their discovery page.

- **User Story 2.2**: As a user, I want to edit my post so that I can update information or correct errors.
  - **Acceptance Criteria**:
    - Users can modify the details of their existing posts.
    - Users receive confirmation upon successful post modification.
    - Modified post details are updated immediately for other users to view.

- **User Story 2.3**: As a user, I want to delete my post when it is no longer relevant or needed.
  - **Acceptance Criteria**:
    - Users can delete their existing posts.
    - Users receive confirmation upon successful post deletion.
    - The post is removed immediately from the discovery page of other users.

### Epic 3: Discovery and Connection
- **User Story 3.1**: As a user, I want to view posts on my discovery page so that I can find interesting activities and potential buddies.
  - **Acceptance Criteria**:
    - Users can view a list of posts on their discovery page.
    - Posts are displayed with relevant details such as activity, location, time, and user.

- **User Story 3.2**: As a user, I want to connect with other students so that we can meet up and participate in activities together.
  - **Acceptance Criteria**:
    - Users can send connection requests to post creators.
    - Users receive notifications for incoming connection requests.
    - Users can accept or decline connection requests.

### Epic 4: User Interaction and Communication
- **User Story 4.1**: As a user, I want to send private messages to other users so that I can communicate and coordinate activities.
  - **Acceptance Criteria**:
    - Users can send and receive private messages.
    - Users receive notifications for new messages.
    - Conversations are saved and can be viewed later.

- **User Story 4.2**: As a user, I want to receive notifications about new messages and connections so that I am updated on interactions related to me.
  - **Acceptance Criteria**:
    - Users receive notifications for new messages, connections, and other relevant activities.
    - Users can access the related feature directly from the notification.
    - Users can customize notification settings.

### Epic 5: Admin Moderation and Management
- **User Story 5.1**: As an administrator, I want to moderate posts and user interactions to ensure a safe and positive environment within the app.
  - **Acceptance Criteria**:
    - Administrators can view and manage all posts and user interactions.
    - Administrators can take appropriate actions, such as deleting posts or suspending users.
    - Administrators receive notifications for reported posts or interactions.

- **User Story 5.2**: As an administrator, I want to manage user accounts and handle reports to maintain the integrity of the app.
  - **Acceptance Criteria**:
    - Administrators can view and manage user accounts.
    - Administrators can handle user reports and take appropriate actions.
    - Administrators can communicate with users regarding reports and actions taken.

### Epic 6: User Profile and Preferences
- **User Story 6.1**: As a user, I want to set up and edit my profile so that I can share my interests and preferences with other users.
  - **Acceptance Criteria**:
    - Users can add and modify profile details such as name, interests, and preferences.
    - Users can view other users’ profiles.
    - Profile changes are saved and updated immediately.

- **User Story 6.2**: As a user, I want to set my preferences for the discovery page so that I can view posts that are relevant to my interests.
  - **Acceptance Criteria**:
    - Users can set and modify their preferences for the discovery page.
    - The discovery page displays posts based on user preferences.
    - Preference changes are applied immediately to the discovery page.


<br>

### Note 

Each user story’s acceptance criteria are crucial in defining the expected outcome and ensuring that the development team and stakeholders have a mutual understanding of what is to be developed. **These should be refined and detailed further during the backlog refinement and sprint planning phases of the project.**