# User Stories

## Posts

### Users should be able to view all Posts when logged in.

Require Authentication: true

- As a logged in user, When I'm on the `/homepage` page:
  - I should be able to see all posts from the people I follow.
  - Each post should display the user's full name, profile picture.

- As a logged in user, When I'm on the `user/current` page:
  - I should be able to see all my post.

### Users should be able to create a Post

Require Authentication: true

- As a logged in user, When I'm on the `/homepage` page:
  - I want to be able to create a new post.
  - Once a new post is created, post should appear in the news feed (newest to oldest).
  - When I click 'post' a new post should be created

- As a logged in user, When I'm on the `/user/current` page:
  - I should be able to create a post from my profile page

### Users should be able to update a Post

Require Authentication: true

- As a logged in user, When I'm on the `/homepage` page:
  - I want to be able to update my post.

- As a logged in user, When I'm on the `/user/current` page:
  - I should be able to update my post from my profile page

### Users should be able to delete a Post

Require Authentication: true

- As a logged in user, When I'm on the `/homepage` page:
  - I want to be able to delete my post.

- As a logged in user, When I'm on the `/user/current` page:
  - I want to delete my post from my profile page

## Comments

### Users should be able to view all comments in a post.

Require Authentication: true

- As a logged in user, When I'm on the `/homepage` page:
  - When I click on a post I should be able to see all comments belonging to that post.
  - When I click on the 'post comment' button it should allow me to create a new comment.


### User Should be able to comment on a post.

Require Authentication: true

- As a logged in user, When I'm on the `/user/:Id` page:
  - I should be able to create a comment on a post that doesn't belong to me.
  - When I click on the 'post comment' button it should allow me create a new comment.


### User Should be able to update their comment.

Require Authentication: true

- As a logged in user, When I'm on the `/homepage` page:
  - I should be able to update my comment in a post I previously comment on.
  - When I click on the 'edit' button it should allow me to make changes to my comment

- As a logged in user, When I'm on the `/user/:id` page:
  - I should be able to update my comment in a post I previously comment on.
  - When I click on the 'edit' button it should allow me to make changes to my comment

### User Should be able to delete a comment.

Require Authentication: true

- As a logged in user, When I'm on the `/homepage` page:
  - I should be able to delete my comment in a post.
  - When I click on the 'delete' button it should delete my comment

- As a logged in user, When I'm on the `/user/:id` page:
  - I should be able to delete my comment in a post.
  - When I click on the 'delete' button it should delete my comment

## Following/Followers

### Bonus Feature

Require Authentication: true

- As a user, I should be able to follow other users.
- As a user, I should be able to unfollow other users.

## Messaging

### Bonus Feature

### User Should be able to receive messages from other users.

Require Authentication: true

- As a user, I want to be receive messages.
- As a user, I want to receive notifications when I receive a new message.

### User Should be able to message other users.

Require Authentication: true

- As a user, I want to be able to message other users.
- As a user, I want to have real-time messaging capabilities, allowing for quick and efficient communication with other users.

### User Should be able to update message.

Require Authentication: true

- As a user, I want to be able to update a message.
- As a user, If message was edit I should display (edit) on message

### User Should be able to delete a message.

Require Authentication: true

- As a user, I want to be able to delete a message.
- As a user, I want the option to delete a message shortly after sending it in case I made a mistake or sent it to the wrong recipient.