# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

In this Chapter you must describe JUST the RESTful API, NOT THE CLIENT. Remember that client and Web API should be totally decoupled.

<h3>Chapter GOALS:</h3>
<ol>
<li> Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API will be used in the project</li>
</ol>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 8 points)</strong>
</summary>

<bloquote>
You can get a maximum of 8 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be:

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>


Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.0 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>1.0</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: GameScores API is a web API that stores game score data. This data is stored into a database, which holds information of for example match score, player and game type.\
The inspiration to create this API was when we needed a service that we could use to keep record of the squash games we play. We extended the idea to also other two-player or two-team games.\
This API can be used to make an app that tracks match records and possibly looks up certain matches or follows things such as match history. The user of this API can also be a scoreboard which then can get a match result and visualize it. It provides a useful start for any scorekeeping application or for example a scoreboard at a sports center.

## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be:

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it.


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: The API permits users track scores of two-player sports and games. A game has a list of matches that have been played. A match has players, a game, time, place, scores and the winner. Players take part in matches. A player has a name, ID and a list of matches that the player has taken part in.

<img src="uploads/relations_among_concepts.PNG"></img>\
Relations among the concepts



## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.0 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>2 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.5</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>1.0</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2:\
Two clients:
<li> First client is an app that allows the user to add, remove and show game scores, players, games. Written in Python, command line interface or a TKinter GUI.
It allows for the user to keep track of their games. They can track their current game and see their past games to compare how they have been doing.They can see who wins and when the game takes place.
The web API can be used so that the client makes HTTP POST requests when they want to create a game score or update an existing game, and HTTP GET requests when they want to view the scores. </li>


<li> The second clent is a web based score table for a sports center. It automatically polls data from the API with HTTP GET requests and visualizes it on the screen. It is easy to use as it only requires a fullscreen web browser and very little setup.</li>




## Related work
---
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

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2:
<li><a href="https://github.com/hyvonhan/Kyykka-Data-API/wiki"> Kyykka-Data-API</a>  is a REST
ful API which records the results of games of 'Kyykkä'. User adds a new game of kyykkä for two teams. While the game is played, the throws and scores of the game can be added to the API. The API also has a database where all the games statistics are stored and can be  viewed at a later time.

This resembles our API in the way that a game is created and its scores and actions can be recorded there and viewed by anyone. Where the example API records data for only one game 'kyykkä', in our API the person can add a custom game or choose an existing one. Similar to us they have scores grouped for players.</li>\
Kyykka-Data-API could be used in a mobile app. This allows easy score saving right after or during the match.

<li>Another similar API to our project is a RESTful api <a href="https://github.com/MySportsFeeds"> MySportsFeeds</a>. In MySportsFeeds fans record information and scores of games. MySportsFeeds has data for sports games. For each game they have score, schechule and player information, which is very much what our API is going to have. Instead of having specific sport games to track, in our API a person can create a custom game if it can't be found in a list of existing games.</li>  

MySportsFeed API could be used for example by a news website scoreboard. This would allow a visualization of a sport data.




## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Main concepts and relations|Jouni Lammi|2 hours|
|API Uses|Jouni Lammi|2 hours|
|Related work|Aleksi Sierilä|3 hours|
|API uses|Aleksi Sierilä|1 hours|
|UML Diagram|Olli Törrönen|2 hours|
|RESTful API description|Olli Törrönen|2 hours|

