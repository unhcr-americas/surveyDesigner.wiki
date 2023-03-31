## Welcome to the surveyDesigner wiki!

An app to support questionnaire design processes. This app is one of the 3 tools to support survey processes through Design, [Collection](https://edouard-legoupil.github.io/HighFrequencyChecks/docs/) & [Analysis](https://edouard-legoupil.github.io/kobocruncher/). 

[![image](https://user-images.githubusercontent.com/1789444/227365905-c2c3cf7b-4519-4033-89c2-4f81e95103e7.png)](https://excalidraw.com/#json=T5e9Cv6rDoCxZwLunuV5M,5H_4ynRxuydIQCfURRjAJQ)

Those components relies on a minimized __technology stack__ that includes:
 1. A data collection server: [Kobotoolbox](https://kobo.unhcr.org/) with its [XlsForm](https://xlsform.org/en/) standard, 
 2. A data documentation server: [RIDL](https://ridl.unhcr.org/) based on [CKAN](https://github.com/okfn/ckanext-unhcr)
 3. A data processing server: [RstudioConnect](https://rstudio.unhcr.org/) with dedicated package and app based on [R statistical language](humanitarian-user-group.github.io/) 


## Entry Points

- Project Scope: https://github.com/unhcr-americas/surveyDesigner/wiki/A-Scope:-What-would-be-a-success-for-the-mission-as-user-of-the-app
- Project documentation: https://unhcr-americas.github.io/surveyDesigner
- Wiki to document the development: https://github.com/unhcr-americas/surveyDesigner/wiki/Home
- Ticket Dashboard: https://github.com/orgs/unhcr-americas/projects/1

## Architecture 

You can find on this image a schema of the package based on two high level object-oriented [R6 class](https://r6.r-lib.org/articles/Introduction.html):

 - [referential](https://github.com/unhcr-americas/surveyDesigner/wiki/D---Annex---Documentation-of-referential-and-questionnaires#referential)  - this object reflects all the elements managed by the [`global-survey-coordinator`](https://github.com/unhcr-americas/surveyDesigner/wiki/A-Scope:-What-would-be-a-success-for-the-mission-as-user-of-the-app#for-the-global-survey-coordinator)

 - [context](https://github.com/unhcr-americas/surveyDesigner/wiki/D---Annex---Documentation-of-referential-and-questionnaires#context)  - this object reflects all the contextualization suported by the [`regional-survey-support`](https://github.com/unhcr-americas/surveyDesigner/wiki/A-Scope:-What-would-be-a-success-for-the-mission-as-user-of-the-app#for-the-regional-survey-support). It reflects the referential based on requirement for each country 

 - [questionnaires](https://github.com/unhcr-americas/surveyDesigner/wiki/D---Annex---Documentation-of-referential-and-questionnaires#questionnaires)  - this object reflects all the elements managed by the [`survey-focal-point`](https://github.com/unhcr-americas/surveyDesigner/wiki/A-Scope:-What-would-be-a-success-for-the-mission-as-user-of-the-app#for-the-operation-survey-focal-point). It transforms the context into one or more than one data collection specific questionnaires (i.e. specific wave plus data collection mode)


[![image](https://user-images.githubusercontent.com/1789444/229226649-9e169006-fba4-42c0-becd-186f930f84d6.png)](https://excalidraw.com/#json=uqrLfAlxZw2bOyf6kR_Qo,PzDa2eUaPOKpngkjWwGBZQ)


## Tools for project documentation

### Issues / Tickets

The [issues interface](https://github.com/unhcr-americas/surveyDesigner/issues) shows the content of the request and then the list of questions and answers. It also contains a full history of status changes.

You can unsubscribe from emails received in an issue by changing the "Notifications" menu in the bottom right hand column of the interface.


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

### Monitoring tickets with Dashboard 

A dashboard is used to [overview tickets](https://docs.github.com/en/issues/planning-and-tracking-with-projects)

- Tickets that developers are working on are blocked on are listed in the `blocked` column. Please explore these tickets and answer the questions.
- Once you respond or are named in a ticket, you will receive an email if a new response is added
- Validation is done by the clients, on tickets added to the Project "Validation" column


Link to [Survey Designer project ticket progress dashboard](https://github.com/orgs/unhcr-americas/projects/1)

### Note about check-boxes

If you open the issue from within the Board, the check-boxes do not work properly.
You need to open the issue as full screen in a new tab:

-  either CRTL + Click from the board to open in a new tab,
-  or click a second time on the title so that the issue opens up in a new page.



### Sprint

Development work is organized through [Scope](https://github.com/unhcr-americas/surveyDesigner/wiki/A-Scope:-What-would-be-a-success-for-the-mission-as-user-of-the-app), [Sprints](https://github.com/unhcr-americas/surveyDesigner/wiki/B-Sprints:-What-would-be-a-success-for-the-mission-as-dev) and [Regular Situation Points](https://github.com/unhcr-americas/surveyDesigner/wiki/C-Situation-Point) so that there's always a prototype to showcase 

