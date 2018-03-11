## What ?
Page is used to kick start the project forward with minimal set of user story requirements and built onwards from there. The page does not attempt to be the all inclusive list of work but just some notes and brainstorming on my personal ideas and how I want to see them moving forward.

## Stories

Why am I not using a table to write the user stories down? The acceptance criteria and notes inside the cells with markdown (assuming they are bullet lists) are super painful to upkeep so trying to just use structured headers. It's not as nice but I think we can manage with these.

### 1 User can navigate into the application
#### Issue
* https://github.com/mikaturunen/tracked/issues/2

#### Story
User can navigate into the application.

#### Acceptance criteria
* User can simply navigate into the application.
* Application displays a login screen of sorts
  * Communicates clearly that the user has to login

#### Developer notes
* At this point it's completely okay to leave out every other detail of the front page, just have a login screen open up and we'll later on figure out how we want to display everything else around it.
* Check that user does not have a session
  * Are we going to use JWT? Probably.
* Display a simple login dialog/window/menu that can be used to login into the application
* Setup the front build chain
* For now we are serving the front components from the same node.js application as the API's themselves.
  * Why? Because we are going to just throw it running into Heroku and kind of fire-and-forget the infra. We do not want to start setting up anything fancy at this stage. Just simple Heroku workers to churn on it. 
  * Optional way of doing it would be for example to deploy static assets to S3, use EC2 to run the app and spin onwards from there but this will do for now. Simplicity = speed, at this point.
* use `koa-static` for serving the static assets, create the typescript compatible react-redux build chain into `/release` directory where the node.js app can serve them.

### 2 User can login 
#### Issue
https://github.com/mikaturunen/tracked/issues/5
#### Story
#### Acceptance criteria
#### Developer notes

### 3 User can logout 
#### Issue
* https://github.com/mikaturunen/tracked/issues/6
#### Story
#### Acceptance criteria
#### Developer notes

### 4 User can register
#### Issue
* https://github.com/mikaturunen/tracked/issues/7
#### Story
#### Acceptance criteria
#### Developer notes

### 5 User session expires
#### Issue
* https://github.com/mikaturunen/tracked/issues/8
#### Story
#### Acceptance criteria
#### Developer notes

### 6 User can log hours
#### Issue
* https://github.com/mikaturunen/tracked/issues/9
#### Story
#### Acceptance criteria
#### Developer notes
