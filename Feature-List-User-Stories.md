# Web App - Features

## Posts

### Users should be able to view all Posts when logged in.

Require Authentication: true

Method: GET

- As a user, when logged in I should be able to see all posts from the people I follow.
- As a user, each post should display the user's full name, profile picture.

### Users should be able to create a Post

Require Authentication: true

Method: POST

- As a user, I want to be able to create a new post.
- As a user, once a new post is created, post should appear in the news feed (newest to oldest).

### Users should be able to update a Post

Require Authentication: true

Method: PUT

- As a user, I want to be able to update my post.

### Users should be able to delete a Post

Require Authentication: true

Method: DELETE

- As a user, I want to be able to delete my post.

## Comments

### Users should be able to view all comments in a post.

Require Authentication: true

Method: GET

- As a user, when I click on a post I should be able to see all comments belonging to that post.

### User Should be able to comment on a post.

Require Authentication: true

Method: POST

- As a user, I should be able to create a comment on a post that doesn't belong to me.

### User Should be able to update their comment.

Require Authentication: true

Method: PUT

- As a user, I should be able to update my comment in a post.

### User Should be able to delete a comment.

Require Authentication: true

Method: DELETE

- As a user, I should be able to delete my comment in a post.

## Following/Followers

### Bonus Feature

Require Authentication: true

Method: GET,POST,DELETE

- As a user, I should be able to follow other users.
- As a user, I should be able to unfollow other users.

## Messaging

### Bonus Feature

### User Should be able to recieve messages from other users.

Require Authentication: true

Method: GET

- As a user, I want to be receive messages.
- As a user, I want to receive notifications when I receive a new message.

### User Should be able to message other users.

Require Authentication: true

Method: POST

- As a user, I want to be able to message other users.
- As a user, I want to have real-time messaging capabilities, allowing for quick and efficient communication with other users.

### User Should be able to update message.

Require Authentication: true

Method: PUT

- As a user, I want to be able to update a message.
- As a user, If message was edit I should display (edit) on message

### User Should be able to delete a message.

Require Authentication: true

Method: DELETE

- As a user, I want to be able to delete a message.
- As a user, I want the option to delete a message shortly after sending it in case I made a mistake or sent it to the wrong recipient.