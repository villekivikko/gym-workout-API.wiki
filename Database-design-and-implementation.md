# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 9 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://dbdesigner.net">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

**Model for the user:**  
This model contains information related to each user of the API. Each user has their own id as a primary key. The user model will be further used by the Workout model to identify which workouts belong to each user.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Int|Only positive values, auto-incrementing|Used to identify unique users|Unique|Primary key|
|username|String|Max length 64 char|Username that the user prefers|Unique, not null||
|height|Float|greater than 0|Height of the user|Not null||
|weight|Float|greater than 0|Weight of the user|Not null||
|bmi|Float|greater than 0|Calculated bmi for the user|Nullable|| 
|mean_bmi|Float|greater than 0|Mean bmi of all users|Nullable|| 

**Model for the workouts:**  
The next model is for the workouts of each user. Each user can have any amount of workouts. The workouts contain specific information about the workout and also movements from the movements model.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Int|Only positive values, auto-incrementing|Used to identiy unique workouts|Unique|Primary key|
|user_id|Int|Only positive values, references to the User id|id of the User|Not Null|Foreign key (pointing to User.id)|
|workout_name|String|Max length 64 char|Name of the workout|Not null||
|favorite|Boolean|Either True or False|Work out is either user's favorite or not|False by default||

**Model for the movements:**  
This model contains the information related to each movement in a workout. This information will be quite simple; name of the movement, sets and reps will be listed here.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Int|Only positive values, auto-incrementing|Used to identify unique movements|Unique|Primary key|
|workout_id|Int|Only positive values, references workout_id|Used to identify the workout this movement is related to|Not null|Foreign Key (pointing to Workout.workout_id)|
|movement_name|String|Max length 64 char|Name of the movement|Not null||
|sets|Int|greater than 0|The number of sets|Not null||
|reps|int|greater than 0|The number of reps|Not null||

:pencil2: *Do not forget to include a diagram presenting the relations*

![](https://github.com/villekivikko/gym-workout-API/blob/main/database_relationn.png)
---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> of a database or the <var>.db file</var> (if you are using SQlite). You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>
<li>If you are using python, the requirements.txt file.</li> 

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database design, drawing diagram, implementation, testing|Markus Kyllönen|15h| 
|Database design, drawing diagram, implementation and testing|Ville Kivikko|12h| 
|Database design, Database models, Implementation review|Lassi Perälä|10h| 
|Database design, documentation, testing|Katri Säily|11h| 
|||| 
|||| 

## Meeting notes from the second meeting
**Database tables**
* User names should be unique, otherwise okay

**Database implementation**
* BMI should be declared as property so it can be used like 'user.bmi'
* The installation of requirements does not work properly, needs to be fixed (the command was pip freeze, that only creates the file)
* We forgot to commit our latest changes for the github so need to fix that before the next meeting