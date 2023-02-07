# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


---------------------

## Servers

### Create a Server
* As a logged in user, I want to be able to create a server so that I can host conversations with others.
  * I would like to be able to enter server details on a clearly laid out form.
    * I would like the website to take me to the server upon completion of the form.

### Edit and Delete a Server
* As a Server Admin, I want to be able to edit and delete my own servers so that I can manage them.
  * I would like to be able to edit server details on a clearly laid out form.
    * I would like the website to render the server with updated info on completion of the form.
    * I would like to be returned to the home-page upon deletion of a server

### View Servers
* As a logged in user, I want to be able to view my joined servers so that I can see which ones I'm a part of.
  * I also want to be able to view all servers that I can potentially join

-----------------------

## Channels

### View Channels
* As a server member, I want to be able to view server channels so that I can see what topics are being discussed.

### Create a Channel
* As a server admin, I want to be able to create a channel so that I can organize conversations within a server.
  * I would like to be able to enter channel details on a clearly laid out form.
    * I would like the website to take me to the channel upon completion of the form.

### Edit and Delete a Channel
* As a server admin, I want to be able to edit and delete my own channels so that I can manage them.
  * I would like to be able to edit channel details on a clearly laid out form.
    * I would like the website to render the channel with updated info on completion of the form.
    * I would like to be returned to the home-page upon deletion of a server

-----------------------

## Channel Messages

### Read Channel Messages
* As a server member, I want to be able to view server channel messages so that I can stay up-to-date with discussions.

### Create Channel Messages
* As a server member, I want to be able to send messages in a channel so that I can participate in conversations.

### Edit and Delete Channel Messages
* As a server admin, I want to be able to edit and delete all channel messages so that I can maintain order in the conversations.
  * As a server member, I want to be able to edit and delete my own channel message so that I can manage my contributions.

-----------------------

## Memberships

### View Memberships
* As a server member, I want to be able to view all server members so that I can see who I'm conversing with.

### Join Servers
* As a logged in user, I want to be able to join a server so that I can participate in conversations with others.

### Edit and Delete Memberships
* As a server admin, I want to be able to edit member roles and delete members so that I can manage the server.
  * As a server member, I want to be able to leave the server (delete membership) so that I can remove myself from the conversation.


