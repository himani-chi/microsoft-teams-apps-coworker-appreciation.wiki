This app template uses
* PowerApp
* Power Automate
* Microsoft Teams
* SharePoint Online

## UI of the app
The UI/UX of the app is a PowerApp that can be installed at the Teams or Personal scope. 

## Data Layer of the app
The data for the Co-Worker Appreciation aka ShoutOut App is stored in SharePoint Online lists 
* **Shoutout**
* **ShoutoutCreators**
* **ShoutoutSummary**

All of the above lists are created using a Power Automate Flow - **ShoutOut_DeploySPLists** (See the Deployment Guide - [Deployment-Guide](https://github.com/himani-chi/microsoft-teams-apps-coworker-appreciation/wiki/Deployment-Guide))

### List - Shoutout
This list stores the shoutout messages and their details

### List - ShoutoutCreators
This list stores the users who have sent Shout-outs and their Shout-out counts

### List - ShoutoutSummary
This list stores the users who have received the Shout-outs and their Shout-out counts.


## How does the App work?
The App that that renders in Teams is a Power App installed in the default environment. It is called - **Shoutouts**.
This app is installed for the Teams User. The Teams user accesses the PowerApp App to create and send shoutout message. Once a shout-out is sent, the following happens: -
* Message is stored in a SharePoint list - **Shoutout** , as a new list item. 

This event kicks-off a flow named - **ENG_ShoutOut_Summary**. The flow does the following: -

* Send adaptive card in a 1:1 chat to the message recipient. This card also contains a button that links to the Shout-Out App. If the user has this app installed at Personal scope, the app opens up in Teams.
* Update or create list item that contains the creator information in the list - **ShoutoutCreators**.
* Update or create list item that contains the recipient information in the list - **ShoutoutSummary**.

