
# Project Assignment 2

## Group 11:
Hamza Mahmood: 2016-10-0039

Palwisha Naseer: 2016-10-0076

Ramsha Khalil Rao: 2016-10-0138

Raza Hussain: 2016-10-0251 

Wardah Riaz: 2016-10-0146

(Alphabetical Wise)

## Project:   Course Management System 
As per instructions we have describes the report in the following way:

1. Our Client
2. The Problem
3. Scenarios/User Stories
4. LowFi Sketches
5. Entry Interview
6. Set Expectations

## Our Client:
Rolustech, is a software company that does custom web applications development, start-up software development, Mobile optimized website development, Responsive website development. They have developed numerous Web and Mobile applications related to SugarCRM. They are the official SugarCRM partners with the one of the largest development teams in the world. They have worked on a variety of Mobile App categories including Utility, Photography, Finance, Social Networking, Business Apps, News and Navigation.


## The Problem:
From the interview we conducted, our client laid out the problem at hand and described it in the following way:

“We want you to create a Course Management System for us that we can launch or sell further. We want a website that is a viable solution through the provision of a user friendly web/mobile application to assist both students and faculty in course discussions, evaluations and resource sharing.”

## Scenarios/User Stories:
General User Story Format

At the start of every sprint, the team sits together and picks stories based on the priority and availability and estimates them in a collaborative effort. 
Before meeting our client at Rolustech, we prepared multiple 3x5 chits that were used to gain insight about our customer segment. Moreover we also formulated scenarios of our own to test how a general user would utilize the software and also what he/she expects to achieve from certain features.

The format of our user story chits is given below:

>**Story Number** 

>|    As A    | Actor/Person |

>|   I Want   | Action that should be performed |

>|  So That   | What is the expected benefit |

>|  Wireframe | You can add a wireframe for your story card here |

>|  Criteria  | You can provide success and failure criteria here, if you decide to do card based story boards, this appears on the back of the card and can derive the test cases for this feature |

>|  Priority  | This is the priority for this feature |

>|Story Points| This is the estimate normally in Fibonacci size for this feature |

After the meeting, we were able to gather 7 user stories. These basic features will be our primary goal to be achieve in building the software.

**Student Registration**

Story #	001

>As A:	Student

>I Want: To Register

> So That:	I can access restricted areas

>Success Criteria:
> * Username should be unique
> * User email address must be unique
> * Password should be confirmed by having the user re-enter it
> * Password must be at least 8 characters long
> * Username & password should not contain escape characters

**Faculty Registration**

Story #	002

>As A:	Faculty Member

> I Want: To Register

> So That: I can manage resources for my class

> Success Criteria:
> * Username should be unique
> * User email address must be unique
> * User should provide code provided by University
> * Password should be confirmed by having the user re-enter it
> * Password must be at least 8 characters long
> * Username & password should not contain escape characters

**User Login**

Story #	003

>As A:	Student

>I Want: Login

>So That:I can access the restricted areas

>Success Criteria:
>* Username & password should not contain escape characters
>* After successful login user is redirected to User’s Home Page

>Failure Criteria:
>* On Login Failure, user must be informed of invalid credentials

**Add a Course**

Story #	004

>As A:	Faculty Member

>I Want:Add a course

>So That: I can consolidate resources for the course

>Success Criteria:
>* A new course is added to the Faculty Member’s Department & University hierarchy.
>* A blank resource area is created for the course.
>* A Blank forum is created for the course.

**Add Course Material**

Story #	005

>As A:	Faculty Member

>I Want: Add material for course

>So That: Students can access the material

>Success Criteria:
>* A new course material is added for the course.
>* Users can view and access the course material

>Additional Criteria:
>* If the faculty member responsible for multiple courses, he must specify the course for this material
	
**Add a Topic in Course Forum**

Story #	006

>As A:	Faculty Member

>I Want:	Add a discussion topic in course forum

>So That: So that students can discuss the topic

>Success Criteria:
>* A new thread is created in the course forum.
>* Faculty member must specify the topic of discussion.
>* Only registered and currently login users can view and access the forum topic.

>Additional Criteria:
>* If the faculty member responsible for multiple courses, he must specify the course for this forum topic.

**Participate in Discussion topic**

Story #	007

>As A:	Logged in User (Faculty or Student)

>I Want: Participate in a discussion topic in course forum

>So That: My point of view or problem is heard

>Success Criteria:
>* A new reply is added to the thread.
>* User must be currently logged in to the system.
>* Any one visiting the forum thread should be able to see this post

**User Story Links**:

[Participate in Panel Discussion](https://www.pivotaltracker.com/story/show/90095284)

[Add a topic in Course Forum](https://www.pivotaltracker.com/story/show/90095024)

[Add Course](https://www.pivotaltracker.com/story/show/90061168)

[User Login](https://www.pivotaltracker.com/story/show/90060760)

[Student Registration](https://www.pivotaltracker.com/story/show/89982696)

[Registration for Faculty](https://www.pivotaltracker.com/story/show/89982782)

[Add resources/Material](https://www.pivotaltracker.com/story/show/90123680)


## Low-Fi Sketches:

[Student Perspective](https://drive.google.com/file/d/0B13odWYxpWwIdWR4c29WRnpXT3c/view?usp=sharing)

[Instructor Perspective](https://drive.google.com/file/d/0B13odWYxpWwIcmM2MjcxUGJhODQ/view?usp=sharing)

## Entry Interview: 

[Interview link](https://drive.google.com/file/d/0B13odWYxpWwIQld0TU1JeUpxS3M/view?usp=sharing)

## Expectations:

The following points describe what our client expects from us, of how our software will operate and perform functions:

* Students should be able to register to the website, so that they have access to restricted areas.

* Instructors should be able to register to the website, so that they can manage recourses for their course.

* For the registration page details: the username and user email should be unique, password must be 8 
characters long.

* Instructors should be able to add a course they wish to offer under in the corresponding department. This should create a new blank tab under that course’s name and a blank forum should be created for the course. They should be able add resources to their tab.  The students who have registered for this course can view and access the course material.

* Instructors should be able to upload resources under the public course’s page that is visible to all users. (This is not the page that he created to offer a course for which registration is also required).

* Instructors can also add a department. 

* Anyone can have access to the resources that the instructors have kept public. For their separate course pages, only the registered students can have access.

* Instructors should get notification whenever a student registers to his course.

* Faculty member should be able to add a discussion topic in course forum so that students can discuss the topic. Only registered and currently login users can view and access the forum topic.

* Logged in user or faculty member can participate in a discussion topic in course forum. Any one visiting the forum thread should be able to see a post.