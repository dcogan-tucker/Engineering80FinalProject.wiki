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

![ERD Diagram of Database Schema](https://i.imgur.com/sJNq2MC.png)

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
