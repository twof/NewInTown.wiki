## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
The goal of NewInTown is to connect people to others with similar interests, especially those who have recently moved to a new area and are looking to meet others in a similar situation.

#### Audience
People who want to meet other people with similar interests.

#### Experience
The user will first be met with an introduction letting them know what the app is about. After the introduction they will be asked to login or sign up to NewInTown(or Eventbrite?). If they choose to signup, they will be taken through the usual signup flow (username, email, password, etc./Facebook) after which they should be able to immediately be able to log in using their new credentials. Upon login, the user will see a list of events based on a default set of filters (any event within the next week and 20 miles of the user's location). These filters can be altered by the user at any time. Once the user selects an event, they will see further details about the event and be able to sign up/purchase tickets for the event. Should they choose to go, they will be given access to a chatroom with other future attendees. The idea is that once they are in the chatroom, they will talk to each other and organize to meet up at the event.

[Back to top ^](#)

---

### Technical

#### Screens
* Log in
* Event list
* Event detail
* Chat room

#### External services
* Parse on Heroku
* Eventbrite API

#### Views, View Controllers, and other Classes
* Views
  * EventCardViewCell
* View Controllers
  * NearbyEventsViewTableController
  * EventDetailViewController
  * EventChatroomViewController
* Other Classes
  * Event Model
  * EventHelper
  * ParseLoginHelper
  * ErrorHandling
  * Keys

#### Data models
* User
* Chatroom
* Message

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your app_
* [goals for the week]

#### Week 2
_finishing a usable build_
* [goals for the week, should be finishing a usable app]

#### Week 3
* [goals for the week]

#### Week 4
* [goals for the week, should be finishing all core features]

#### Week 5
_starting the polish_
* [goals for the week]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)