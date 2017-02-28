# TweetBoard
TweetBoard is an easy to use web application to create and share interactive boards by composing custom query boxes by using Twitter API.

## Software Requirements
There are 3 types of users in TweetBoard;
* **Admins** - Manage users
 * Super Admin
 * Regular Admin
* **Users** - Application Users
* **Observers** - Non-users who are able to see public or shared content

### Functional Requirements

    **Common User Requirements (Both Admin and Non-admin users)**
  * Users should be able to edit their profile information.
  * Users should be able to delete their profile.

 #### Admin User Requirements
  * A super admin should be automatically created upon application install.
  * Super admin should be able to create, delete, promote regular admin users.
  * Regular admin shouldn't be able create, delete super admin users.
  * Super admin should have all privileges that regular admins have.
  * Regular admin should be able to query, block, delete users.
  * Regular admin should be able to query, block, delete boards.
  * Admin shouldn't be able to modify user information or board.

 #### User Requirements
  * User should be able to login using Twitter.
  * User should be able to sign-up using Twitter.
  * User should be able to create, edit, delete boards if have required privilege.
   * User should be able to search for box in board by name or keyword.
  * User should be able to share his board with anyone by using TweetBoard username or email.
   * User should be able to edit privileges of other users for his shared board.
   * Share invitations send by mail should be deactivated after 24 hours if not activated.
   * If board is shared with non user they may view board in observer mode.
   * If board is shared with user, they may add board to their boards so they can modify board if have required privileges.
  * User should be able create, edit, delete custom box in board.
   * Box may use Twitter REST API.
    * User should be able to create search queries by using UI elements.
    * User should be able add multiple queries to the box.
    * User should be able to set refresh interval for box.
   * Or Box may use Twitter Stream API.
    * Only one stream box may be used per box.
   * Box should have name.
   * Box may have keywords.
   * Box may be scaled and positioned freely in board.

 #### Observer Requirements
  * All non-logged in visitors considered to be an observer.
  * Observers should be able to query and view public dashboards.
  * Observes should be able to view private boards that are shared with them.
  
### Non-Functional Requirements
 * System should be designed as a client server application.
 * RESTFUL API should be written in NodeJS / Express framework.
 * NoSQL database should be used for data storage
 * Client Web application should be written with React considering responsive approach.

## Mockups
We will be using Marvelapp for prototyping. 

https://marvelapp.com/fad641g/screen/25359830