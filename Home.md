## Welcome to the surveyDesigner wiki!

- Project documentation: https://unhcr-americas.github.io/surveyDesigner
- Wiki to document the development: https://github.com/unhcr-americas/surveyDesigner/wiki/Home
- Ticket Dashboard: https://github.com/unhcr-americas/surveyDesigner/projects/1

## Package Architecture 

You can find on this image a schema of the package based on two high level object-oriented [R6 class](https://r6.r-lib.org/articles/Introduction.html):

 - [Referential](https://github.com/unhcr-americas/surveyDesigner/wiki/D---Annex---Documentation-of-referential-and-questionnaires#referential)  - this object reflects all the elements managed by the [`referential-manager`](https://github.com/unhcr-americas/surveyDesigner/wiki/What-would-be-a-success-for-the-mission-as-user-of-the-app#for-the-survey-referential-manager-at-regional-level)

 - [Questionnaires](https://github.com/unhcr-americas/surveyDesigner/wiki/D---Annex---Documentation-of-referential-and-questionnaires#questionnaires)  - this object reflects all the elements managed by the [`survey-manager`](https://github.com/unhcr-americas/surveyDesigner/wiki/What-would-be-a-success-for-the-mission-as-user-of-the-app#for-the-survey-manager-at-operation-level). It transforms the referential into one or more than one contextualized questionnaires


[![image](https://user-images.githubusercontent.com/37626302/226947306-7fcda0a8-0155-499a-8ef6-6d5384400d8d.png)](https://excalidraw.com/#json=MLZ_kqnc5dWFE4DoMAYbV,iTNJ40WGFkxTBEHpybCN6Q)

## Tools for project documentation

### Sprint

Development work is organized through [Scope](https://github.com/unhcr-americas/surveyDesigner/wiki/A-Scope:-What-would-be-a-success-for-the-mission-as-user-of-the-app), [Sprints](https://github.com/unhcr-americas/surveyDesigner/wiki/B-Sprints:-What-would-be-a-success-for-the-mission-as-dev) and [Regular Situation Points](https://github.com/unhcr-americas/surveyDesigner/wiki/C-Situation-Point) so that there's always a prototype to showcase 

### Monitoring tickets with Dashboard 

A dashboard is used to [overview tickets](https://docs.github.com/en/issues/planning-and-tracking-with-projects)

- Tickets that ThinkR developers are blocked on are listed in the `blocked` column. Please explore these tickets and answer the questions.
- Once you respond or are named in a ticket, you will receive an email if a new response is added
- Validation is done by the clients, on tickets added to the Project "Validation" column


Link to [Survey Designer project ticket progress dashboard](https://github.com/orgs/unhcr-americas/projects/1)


### Ticket content 

Ticket template are created through the following files [https://github.com/unhcr-americas/surveyDesigner/tree/main/.github](https://github.com/unhcr-americas/surveyDesigner/tree/main/.github)

You will see in our tickets that there are at least three parts:

-  As...
-  Validation Criteria
-  Technical How

These parts are primarily for developers to know what and how to handle the requirement.
Upon validation, you will see the "Validation Criteria" section evolve with instructions or screenshots that allow you to validate the ticket. We ask you to:

-  To check the boxes of each of these criteria if you validate them
-   Add a message in the thread of the issue to let us know if you validate it completely, or if there are corrections to make.

Then, we will close the ticket and reopen all those that would be necessary

### Note about check-boxes

If you open the issue from within the Board, the check-boxes do not work properly.
You need to open the issue as full screen in a new tab:

-  either CRTL + Click from the board to open in a new tab,
-  or click a second time on the title so that the issue opens up in a new page.


### Issues / Tickets

The issues interface shows the content of the request and then the list of questions and answers. It also contains a full history of status changes.

You can unsubscribe from emails received in an issue by changing the "Notifications" menu in the bottom right hand column of the interface.
