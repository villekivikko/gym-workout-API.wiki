# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
In this section we are going to evaluate also the project management


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 4.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Future work is provided and carefully thought out: <strong>1.5</strong></li>
</ul>
</bloquote>

</details>

---



**Friendly competitions between the users**  
  
The thing that our project was lacking the most was the absence of features that compare the users and their workouts and movements between each other. 
It would be nice to implement different competitions for the users. For example, the users would be informed that a workout competition will start on a certain day. The users that are interested in joining the competition would then apply for the competition. After this the workouts of the users could be tracked during a time period from the beginning date to the ending date of the competiton. The winner of the workout competition would be the user that worksout the most.  

On first glance, the implementation feels quite simple. A new integer table called e.g. "competition" and boolean table called e.g. "joined_competition" could be added to the user resource. During the competition time period, the workouts of users that have applied for the competition ("joined_competition" table set as "true") would be counted in the "competitions" table. The competition users would then be compared between each others and the user with the highest value in the "competition" table would win the competition.  

**General averages of the Users**
  
It would have also been interesting to make more detailed calculations between the users. The idea of a BMI calculator has been explained in the earlier deadlines. However, the idea of the BMI calculator could be further enhanced into calculating the averages of information such as user's heights and weights. It could be possible to collect more data related to the users. This data could be for example, the age of the user.  

**Client for the API**  
  
The course had to be completed at slightly faster speed for our group so unfortunately we did not have enough time to implemet the Client for the API. It would have been extremely fascinating to get the API working on a more user friendly GUI.

## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



**More designing work before rushing into coding**  

This is something that every single programmer is most likely familiar with. There were multiple occasions where time could have been saved by allocating more time into discussing and designing the implementations that we are going to do next. This lesson was learnt especially while working on the database design.  

**Using the project model provided by the course straight from the beginning**  

Once again, some planning and research would have solved this issue instantly. We started off making the project on a template that made sense to us (everything is located in the same file). While getting further in the project, it ended up being essential to refactor the code to fit the project model. The refactoring was not that complicated task and it was handled quite shortly, but obviously some time could have still been saved.  

**The multiple meetings seen in the working life are mandatory**  

Sometimes it feels like going into multiple meetings and feature related kick-offs in the working life is unnecessary. This course helped with understanding that this "wasted time" might actually end up saving A LOT of time. During the course the schedule was bearable and our lack of pre-code meetings wasn't the end of the world. However, it might give a company significant financial benefits if the projects are finished on/before deadlines. 



## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

**Difficult parts**  

The environments used and the flask itself sometimes caused difficulties. As the group contained four groupmembers, we had sometimes issues getting the exact same code ran. In multiple occasions, especially database related populations etc. worked differently for certain group members. These issues were usually solved by remaking the environments for the code. It is a bit unfair to state this as a difficulty related to the project. It could have been just because of our low experience working with APIs.  

Some of the test cases were a bit hard to implement. Espacially tests related to POST and PUT methods. While playing around with the project through "Talend API tester", especially error codes "400" and "415" seemed to pop up quite inconsistently. However, after we got more familiar with schema validator, these difficulties were solved.  
    
**Easy parts**  

The easiest parts of the project were related to the running of the coverage and testing tools provided. Everything related to the topic was well explained and quite straight forward. There is no need to forcefully make this topic more difficult though. It was interesting to spend some time understanding why certain code is not being run in the coverage tests. In pytests it was interesting to see why the warnings are reasonable to fix even though the project builds fine.

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficults parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



 

## Comments about the course

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---
---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Useful course feedback - what we should change, what we should keep: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

Exercises with automatic checkings are always nice. You get instant feedback about the task, which helps to understand what went correctly and what did not. The exercises also are nice "checkpoints" (getting the green tap feels nice) while performing the course.

It would be better however if all of the exercises were instantly open. The participants that want to proceed in the course on their own speed (especially faster) could benefit if all of the exercises were open instantly. If the participant works full-time, the possibility of "speed run" the exercises in a weekend or two (or whenever there's time) would be nice. Deadlines could and should still be a thing. 

Some of the evaluation criteria are a bit vague and does not always explain what is really wanted. These things then clarify at the meetings, and require coming back to them if more points are wanted.


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Reflection, feedback|Markus Kyllönen|0.5h| 
|Reflection, feedback|Lassi Perälä|1.5h| 
|Reflection, feedback|Ville Kivikko|1h| 
|Reflection, feedback|Katri Säily|0.5h| 
