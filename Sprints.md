# Engineering 80 Final Project Sprints Documentation

## About

A group project assigned by Sparta Global to create a web-based application to manage weekly feedback for 1-to-1s between trainees and trainers within the academy.

## Sprint 0

### Planning

Our client acting as our trainer briefed us with the project, the types of users they want, and what the system should be able to do. With this information, we discussed as a group how we would go about forming requirements out of this, but prior to doing so prepared questions for the client to further clarify the brief, making sure no assumptions were made regarding functionality or MVP.

#### Requirements

Upon going through these questions with the client, the scrum master formed the requirements, grouping them by user as shown below:

1. Trainees
   - Trainees should be able to set their password when they first log in
   - They should be able to see key details as soon as they log in, including the stream they are on, their name and their trainers name
   - They should be able to see a list of the previous week 1-1 forms, being able to click on each for more details and edit the current week's form up until the review with the trainer on the Friday of each week
   - They should be able to add comments about their progress for a given week, and grade their own performance. The trainee should then be able to save the their progress, and then submit it to let the trainer know they have completed their progress form
   - A form not saved by the end of Thursday midnight is considered to be late, and the trainee should be prompted to to fill in the form if this is the case
2. Trainers
   - Trainers should have an account which they can log into to track their trainees 1 - 1 forms.
   - They should be able to see a list of trainees and the key details in their current stream when they log in
   - They should have a page to see an overall stats breakdown for their trainees, this could include the average grade of the trainees, the average day of the week a form is completed etc
   - They should be able to manage trainees on their stream, by adding or removing them. When a trainee is removed from the system, the data surrounding their 1 - 1 should be kept
3. Admin
   - The main admin should be able to manage the trainers on the system, having the ability to add or remove them

We then worked together as a group to convert said requirements into user stories, each including definitions of done, test cases, and additional notes about the view and backend to assist in development.

All the user stories were then added to the project board on JIRA and given a priority (of either major, minor or trivial). Some were marked as pending so that we could revisit them, reasons being that they were potentially duplicates, needed input from the client, or we planned to include them in EPICs.

#### User Stories Review with Client

After adding priority to all user stories on JIRA, the scrum master informed the client we were ready for their review, whereby priorities were amended, and wording for certain user stories was changed, in addition to adding user stories that were overlooked or missed.

### Development

Before commencing ending this sprint and commencing with the real bulk of the project, there was some further set up required in form of designing and creating the database schema, an entity relationship diagram shown below:

![ERD Diagram of Database Schema](../../raw/master/src/main/resources/static/images/one-to-one-tracker-erd.png)

Interfaces for services were also created so that development could ensue without relying on certain being implemented, thus reducing bottlenecks. In regards to the view, Mock ups were designed for the login, home page, and feedback form in different variations, these presented to the client to make sure they were happy and make tweaks before creating into html.

## Sprint 1

### Planning

To kick off sprint one we began by allocating the primary tasks that would build the base for the future of the project. This entailed getting the login completely working, as well as implementing the creation and removal of certain users from the system.

### Development

We began by allocating tasks purely based on who wanted to do what. Some began with the login page, others with basic account CRUD operations such as trainers being able to add new trainees and finally some working on the view and controller, in order to keep things simultaneous between all layers of MVC.

We had also decided that it would be best to add javadocs to our code so that if any other groups were to pick up our code later down the line they could understand what our intentions were. In this instance we made sure to create javadocs for variable names within the entities because this allowed for there would be no need for interpretation of what those variables may do.

Additionally we decided it would be well suited to begin work on the main functionality of the project in order to produce an MVP as quick as possible. So work began on creating the 1 to 1 feedback sheet, making sure the user could edit what they had written. We encountered some problems within this section as the mockup produced in Sprint 0 proved very difficult to replicate. However, despite this we still managed to apply all our knowledge collectively and calculate a method of doing so.

The feedback sheet was clearly a difficult area and require much of our attention in these early stages as our model map attributes didn't seem to be getting passed to the controller. After a while of deliberating, we managed to find a work around that proved to hold strong for the application at hand, therefore we stuck to this and moved on to elsewhere within the project.

### Review

We found that within this sprint, we had a few issues that paused the entire operation. We knew from previous projects that there are two ways of dealing with such an issue. The first is to ignore it and move on as time spent too long on a specific problem is wasted time where efforts can be put elsewhere. We however dealt with it differently, as a lot of people were stuck in limbo waiting for these issues to work, as there were dependencies, we decided it would be best to put our collaborative mind to work. This allowed us to solve the problem quicker and more effectively. We did however feel that the github repository was all over the place, with some pull requests sitting waiting to be approved for sometimes hours.

### Retrospective

In the future sprint we will definitely focus on ensuring that pull requests are paid attention to such that dev can be up to date. We also would like to make sure that the allocations of tasks is more direct, as a couple of times a few people would be sitting waiting for something to do. Due to the vast number of dependencies we would like to utilised paired programming more so we can really power through some of the meatier user stories.

## Sprint 2

### Planning
For this sprint, we were allocated the remaining tasks from the backlog:

  * As a trainer I want trainees to be able to edit only the current week's form so they don't edit the previous weeks.
  * As a trainee I want to see if my form for the week is late, so that I can still fill it in before my meeting.
  * As trainer I need to be able to lock previous weeks so that trainees can't change that information.
  * As a trainee I want my form to be visible to only my current trainer so I maintain my privacy.
  * As a trainee I would like to submit my feedback so that the trainer can notice that I have completed the feedback for this week.
  * As a trainer I want the current week's form to be locked after submission and review each week so that trainees can't edit completed forms.
  * As a trainee I would like to save my feedback sheet progress so that I am able to come back to it at a later date.
  * As a trainee I want the information about each week abstracted from view so I only see what I need or request.
  * As a trainee I would like to be able to view my stream name, trainer name and my name so I know that I have the correct details.
  * As a trainer I would like to keep data from any past trainees so that I can go back and look at data from previous individuals.
  * As an admin I want to be able to see a list of all the trainers on the system so that I can track who are the current trainers.
  * As a trainee I want to be able to see if my form has not been started so that I can begin filling it in.
  * As a trainee I want to be able to see if my form has been submitted so that I know that it is ready for my meeting.
  * As a trainee I want to be able to see if my form is in progress so that I know I need to complete it.
  * As a trainee and trainer I want forms to be considered late if not submitted before deadline so that trainees and trainers can be prompted.
  * As a trainee, I want to set my own password when logging in for the first time so that it is different to what system provides and only I know it.

### Development
We assigned and did the following tasks:

* Aaron Banjoko
  * Added tests for AdminService
  * Added ability for an Admin to edit, add and delete a trainer.
* Bradley Williams
  * SCRUM master
  * Fixing issue with styling bug on trainer page.
  * Fixing issue with trainer access with trainee feedback.
  * Changed styling of trainee home page.
  * Changed styling of profile page.
  * Fixed group dropdown in admin trainer creation.
* Dominic Cogan-Tucker
  * Fixed bug in calculating average grade for a trainee via the mainController.
  * Added method to check if password change is required.
  * Added check and redirect if password is requred to change.
  * Added redirect on successful password change.
  * Added check in model to see if Unlock button needs to be disabled
  * Added Unlock button disabled feature.
  * Added feature to now allow trainers to not be assigned to a group
  * Fixed issue with deadline date and added message to the model
* Joel Fright
  * Added restriction to trainers to not be able to edit trainee textboxes.
  * Adding feature for trainee to save their feedback before submitting
  * Rearranged certain methods
  * Fully implemented Feedback functionality
  * Fixed issue with streamService declaration being erroneously assigned
  * Fixed issue with row click within the trainer home page
  * Added feature for trainers to add comments to a feedback sheet.
  * Complete redesign of the Competencies page to better suit a mobile interface.
  * Abstracted JavaScript code into separate files.
  * Added name and week number to feedback.
* Kurtis Hanson
  * Moved unlock week button next to other buttons.
  * Added a ManageGroupController.
  * Added a Manage Group view page.
  * Clean up Trainer home and moved it to manage group.
  * Change redirects manage group page.
  * Moved objects in model from IndexController to ManageGroupController.
* Malik Shams
  * Documentation
  * Restored previously required code removed by accident
  * Added feature for feedback overdue status to be updated with someone logs in
  * Added a feature to visually show the status of the feedback sheet with colours in the trainer page.
  * Fixed issue with admin page crashing.
* Wahdel Mills Woodhouse
  * Added test for AdminController
  * Added test for ErrorController
  * Added test for FeedbackController
  * Added test for GroupController
  * Added test for IndexController
  * Added test for LoginController
  * Added test for MainController
  * Added test for TrainerController
  * Added test for checking correct page is loaded for /login mapping
  * Added Feature for trainers to unlock a week for submitting feedback sheets for trainees.
  * Fixed issue where current week wasn't directing to correct page.
  * Fixed issue where status block wasn't working.

### Review
Overall the work rate of the sprint was very good, and we all worked efficiently and effectively as a team. There were few merge conflicts, and when they did occur they were dealt with swiftly. We also found we completed non-essential user stories without realising it and so this speed up development. A lot of testing was also done in this sprint to ensure that features work as intended. Styling consistency was also a priority for this sprint.

### Retrospective
Given the time constraints as well as other events out of our control, we did very well in this sprint. Future improvements that could have been done were utilising more tests, with perhaps the creator of a feature writing their own tests.
