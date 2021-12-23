Here we present the description and planning of our iterations. Also we describe the particular use cases taking into account the particular RADIT stages.

# GENERAL ASSUMPTIONS
* The developing team is created by 6 individuals with same skills and knowledge;
* As every worker has similar skills, knowledge and competence, every worker will get 30 euros per hour;
* 45 hours per week was decided to be necessary for finishing the project;
* iterative and incremental life cycle will be used while UDP being the methodology;
* The deadline will be December 23th;
* Java 8 programming language will be used for the application;
* Visual Paradigm will be used for the project management, as it allows to generate different diagrams by automatically generating codes;
# Requirements

Each of the following functional requirements is a combination of two parallel functional requirements - for client side and for server side, for example FR4 = FR4.C (where "C" stands for "client) + FR4.S(where "S" stands for server).
* FR1: _User_ authentication
* FR2: CRUD system for _User_
* FR3: CRUD system for _Disease_
* FR4: make appointment
* FR5: CRUD system for medicine
* FR6: managing  Vaccination
* FR7: managing  Notification

# Why one class per use case?
As young developers, the team estimated the class-containing project to be build-up with maximum efficiency. The frustration of complexity is highly neglected by the team. So, we decided to create each class separately and at the epilogue, to adjoint them to one-another. It is more easily understandable, and as the design of each class were done by many team members, at the end it was easy to make opinion trade about the final performance of the software.

# Use Cases
* [Use case](https://drive.google.com/file/d/1xQnU96Q3lSCX30cJ0_sDpb6CXWfm6paT/view?usp=sharing) diagram for the client: [![client.jpg](https://i.postimg.cc/V6m7JkSv/client.jpg)](https://postimg.cc/f3q7FZfQ)
* [Use case](https://drive.google.com/file/d/1iJFT_B9l9nTER284EJjlPYCjHRZJmhlG/view?usp=sharing) diagram for the server:  [![server.jpg](https://i.postimg.cc/fy00Zxw9/server.jpg)](https://postimg.cc/RJ40LJJS)

Each of the following use cases is a combination of two parallel  use cases, for example: UC1 = UC1.S(server) + UC2.C(client).
* UC1: FR1,FR2
* UC2: FR3
* UC3: FR4
* UC4: FR5
* UC5: FR6
* UC6: FR7

# ITERATIONS
* İteration 1 - UC1
* İteration 2 - UC2
* İteration 3 - UC3
* İteration 4 - UC4
* İteration 5 - UC5
* İteration 6 - UC6
## Work distribution in the field of iterations
[Who works with each iteration?](https://docs.google.com/spreadsheets/d/1Z2P7GSG5MHBVgduAXRf_QO2I-TiHMeekmb3zFQKZgrI/edit?usp=sharing)
[![Zrzut-ekranu-2021-12-20-o-23-19-06.png](https://i.postimg.cc/D0xj47Wm/Zrzut-ekranu-2021-12-20-o-23-19-06.png)](https://postimg.cc/Pv8zBsQk)
### Why the distribution like that?

As we are young software engineers, who definietely have much to explore in the huge field of software enigneers we wanted to let each of our team member to develop working with requirements, analysis, design, iteration and testing while working with project like that. That is why we decided to assign 2 people to each iteration. Moreover, the division where one person is always doing only testing is more clear. It also let use improve our cooperation - it may seem a bit complicated and unecessary at first, but for us it is very important. It really helps with maintaining our cooperative relations, and makes everyone more alert and more aware of the current state of project.
## Iteration 0
In this phase we are going to define the basic goals of the project. Cost of this iteration is 1000€.


This iteration is focused on the planning part of the project. As functional requirements are clear, and  we can start implementations.

### Priorities Tables

The [priorities table](https://docs.google.com/spreadsheets/d/1xVtFx_rijIusF54xzdCg4ObCykuV34qQnPKTP6GpE6s/edit?usp=sharing) consists each hours estimation corresponding to functional requirements. Since our application is a client-server app, we have the priorities tables for functional requirements corresponding to the client and to the server separetely. The general priorities table is a combination of the values for client side and server.

The table was done by considering the each RADIT specification and its stipulation of the temporal period. As the highest time is requested by definement of requirements, its timic requisite is the highest. Both client and server charts are done separately by appraising the demands of the project.

[![Zrzut-ekranu-2021-12-23-o-21-23-56.png](https://i.postimg.cc/Vv5T2rRp/Zrzut-ekranu-2021-12-23-o-21-23-56.png)](https://postimg.cc/7J8m2Ljn)

Priorities table for client side: [![Zrzut-ekranu-2021-12-23-o-21-23-43.png](https://i.postimg.cc/wvR4V8jY/Zrzut-ekranu-2021-12-23-o-21-23-43.png)](https://postimg.cc/DJFcvNGx)

Priorities table for server side: [![Zrzut-ekranu-2021-12-23-o-21-23-35.png](https://i.postimg.cc/rpKfVXWR/Zrzut-ekranu-2021-12-23-o-21-23-35.png)](https://postimg.cc/CZpG72cw)

### calendar
the [calendar](https://docs.google.com/spreadsheets/d/1nxpeLoJhU9cbYNNACeehbpa57wHuEecE/edit?usp=sharing&ouid=107301911791216418268&rtpof=true&sd=true) is designed by considering all iterations, hours estimation and UDP planning
[![Zrzut-ekranu-2021-12-20-o-22-23-46.png](https://i.postimg.cc/3xxhqwjf/Zrzut-ekranu-2021-12-20-o-22-23-46.png)](https://postimg.cc/6ygF2tmC)


## Iteration 1
* _18/12/21_
In this iteration the Use Case 1 is handled = developing of the _User_ class. The class is implemented with the attributes and methods enabling to create, read, update and delete the user identifying information, that are vital to maintain a personal account for user.  The Requirements, Analysis and Implementation were done by Hania, Testing part is done by Fuad. [Here](https://drive.google.com/file/d/1VXEXLc8WMwANGs2c_uo2gL6z5enWBBQQ/view?usp=sharing) you can see class diagram for this iteration.

## Iteration 2 
* _19/12/21_
This iterarion is related to the Use Case 2. The _Disease_ class is developed. Implementation is focused on enabling gathering the charasteristics of the potential disease. The Requirements and Implementation were done by Julia and Testing part has been done by Bafode. The _disease_ class diagram may be seen [here](https://drive.google.com/drive/folders/1HWSu113GgmIoS2B2uXLS_zYQjeOBZhwV?usp=sharing).

## Iteration 3
* _20/12/21_
This iteration is focused on developing the Use Case 3. This use case is responsible for making possible for the user to set _appointment_.
The Design and Implementation were done by Elif and Testing has been done by Nisa. The disease class diagram may be seen
 [here](https://drive.google.com/drive/folders/1ZKJrfIUi2_wDO00cGJvb3WL-QDMkMdsd?usp=sharing).

## Iteration 4
* _21/12/21_
In this Iteration the use case 4 has been handled, which implies that the CRUD _medicine system_ has been developed. It is an essential part of the systems for managing the treatment process. The Design and Implementation were done by Nisa and Testing has been done by Elif. The disease class diagram may be seen [here](https://drive.google.com/drive/folders/1wHhvJPqSCyuP4WBWiePWtoy7S93zeCHa?usp=sharing).


## Iteration 5
* _21/12/21_
In the Iteration 5 the effort to obtain the Use Case 5 has been made. Here the class for managing the _vaccination_ has been developed. We considered all the essential issues for managing the vaccination. The Requirements and Implementation parts have been fulfilled by Bafode, Testing has been done by Hanna. The vaccination class diagram may be seen [here](https://drive.google.com/file/d/1S2wVx4VWQ4HN_pmW0nul56gbGFi0wkAw/view?usp=sharing).

## Iteration 6
* _22/12/21_
Iteration 6 is related to use case 6, which implies the development of the _notification_ class. It finds its use in sending and receiving notifications from the system.
The Requirements, Analysis and Implementation parts have been fulfilled by Fuad, Testing has been done by Julia. The notification class diagram may be seen [here](https://drive.google.com/file/d/13xNjqFjitbE335GNIwbqyHqQiXl_IQBT/view?usp=sharing).
## Iteration 7
as it is the final iteration, the team has fullfilled all the other iterations, implementations and testings, it is a transitional period for launching the project.
