# Important information for Deadline 1

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: This RestAPI allows users to GET, POST, DELETE and PUT (edit) gym workouts, which are located in a common database. These features are available for all registered users, with the exception that only the creator can edit and delete their own workouts. 

This API is a part of a bigger (imagined) service called Healthy Life Heaven. Healthy Life Heaven consists of gym workouts, diets, and hints for a healthy life. With this service, people can share their own workouts, diets and hints for other people to try and use, as well as get new knowledge and workouts for themselves. 

With this API, users can easily upload and download new gym workouts. The workout are categorized whether they are meant for bodybuilding, weight lifting, power lifting, losing weight, or a combination of these.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.



A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>



Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

:pencil2: Write your text here and draw the diagram

The API permits the user to add their own workouts to the database. Later on the user has the ability to edit and delete their workouts. Each user
can have as many workouts as they want. Movements can not be modified. Each user has their own profile which collects important information such as height and weight. This
information can be later on used to calculate health related values such as BMI. The user has the ability to have "favorite" workouts.

![](https://github.com/villekivikko/gym-workout-API/blob/main/relation1.PNG)

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients or services that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: *Write your text here*

Additional services, where our API could be used are apps meant for coaching and training services. For example, the exercise coaches can use an app to make workout planning and sharing with customers easier. Websites of coaches are meant for selling their coaching services, and our API provides the functionality of managing workouts and movements and also making workout plans. Also, forwarding workouts to customers is easy and effortless. The app would allow the coaches to create new workouts, edit existing ones, and track their clients progress, because the clients would be sending their completed workouts through the app to the API and therefore also coaches could see them. To achieve this, the app would use the REST API to create new workouts in the database by sending a POST request. The app would also use the API to retrieve workout information for display in the app by sending GET requests. Additionally, the app could allow users to edit their workouts by sending PUT requests to the API, and delete workouts they no longer need by sending DELETE requests.

Another example is that a Fitness Social Network could use the REST API to enable users to share their workouts with other users. The service could allow users to view and "like" other users' workouts, and could also enable users to search for workouts based on categories such as bodybuilding, weight lifting, power lifting, and losing weight.

The API could also be used by a service, that can use GET to retrieve user data like workout history and user information. This service could be incorporated in a health and fitness app that gives the users personalized workout plans based on their goals, height, weight and previous workout history. The Gym workout API could be used in this case to access a database of existing workouts and allow users to create workouts and share them with others. This service could also be combined with other services like calorie tracking or diet planning. 

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.

</bloquote>

</details>

---



:pencil2: *Write your text here*

The Fitbit API is used to let third-party applications access and write data on behalf of the users. The data that the API uses is realted to health and fitness.

The type of the API is pure REST. As the Fitbit API only needs to give the data to the user, it is not necessary for the server to request anything from the client. 

An example client could be a smart watch that requests data from the server which will be used to give the user information about their health and well-being.  

https://www.programmableweb.com/api/fitbit  

The wger Workout Manager is used to access lists of different exercises. API Key can be used to access private user created workouts. 

Once again, only requests from the client and answers from the server are needed, so this API is also REST. 

An example client could be calendar software that syncronizes exercise plans from the server.

https://wger.de/en/software/api  

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Setting up github, idea planning, image sketching, wiki writing|Ville Kivikko|7h| 
|Setting up github, idea planning, information research, wiki writing|Lassi Perälä|7h| 
|Setting up github, idea planning, information research, wiki writing|Markus Kyllönen|7h| 
|Presentation preparation, getting familiar with the plan and thinking of improvements|Katri Säily|2h| 
|||| 

## Meeting notes from the first meeting

**Description & concept**
* The idea is functional and something that we can execute for this course
* The description of the concept is okay but the diagram needs improvements. For example the relations between concepts should be drawn more precisely.
* Gym workouts with movements and user favorites are considered to be enough as the scope of this project 

**Use cases**
* The initial use cases are out of scope because they are describing the persons using them rather than the apps using the API.
* We should add a second client that is algorithmic so it fetches data from the API and aggregates it somehow 

**Related work**
* Nothing to correct there