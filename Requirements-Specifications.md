### Task Basics
---
US 01.01.01
As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested.
##### Use Case 1:  Add Task
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester |
| **Goal** | Add a Task  |
| **Trigger** | Owner has a task to add |
| **PreCondition** | Requester knows title, description, and initial status  |
| **PostCondition**| Task is add to a task list. |
| **Flow** | 1. Requester indicates that they would like to add a task <br> 2. System prompts for title, description, and initial status <br> 3. Requester will enter details of the task <br> 4. System will save details and add task to task list  |
| **Exceptions** | 3. Requester does not fill out mandatory fields <br> 3.1 System prompts again for details <br> 3.2 Requester enters details <br> 3.3 System saves details <br> 4. System is unable to save <br> 4.1 Task is not stored, and presents error to owner  | 
| **Includes**| Browse Task List |
| **Extends** | |
| **Related Artifacts** | |

---
US 01.02.01
As a task requester, I want to view a list of my tasks, with their titles and statuses.
##### Use Case 2: View List of Tasks  
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester |
| **Goal** | View a list of my tasks |
| **Trigger** | Requester has tasks they want to view |
| **PreCondition** |  Requester has tasks |
| **PostCondition**| On success, task list is displayed for the requester |
| **Flow** | 1. Requester Opens app <br> 2. Requester requests information from system <br> 3. System requests information from external database <br> 4. System displays list of tasks  |
| **Exceptions** | 4.1 If Requester has no tasks, nothing is displayed | 
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

---
US 01.03.01
As a task requester, I want to edit the details for any one of my tasks.
##### Use Case 3: Edit Details of Task  
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester |
| **Goal** | Edit details of task |
| **Trigger** | Requester wants to edit task information |
| **PreCondition** | Requester has at least one task  |
| **PostCondition**| Task details are updated |
| **Flow** | 1. Requester selects an task to edit <br> 2. System prompts Requester to edit existing task <br> 3. Requester inputs new information <br> 4. System edits and displays new task info  |
| **Exceptions** | 2.1 Requester cancels edit <br> 2.2 System closes prompt and does not edit task <br> 4.1 System fails to save new task <br> 4.2 System restores previous task  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

---
US 01.04.01
As a task requester, I want to delete a task of mine.
##### Use Case 4: Delete Task  
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester |
| **Goal** | Delete a task |
| **Trigger** | Requester chooses to delete task |
| **PreCondition** | Requester has a task to delete  |
| **PostCondition**| On success, task is removed |
| **Flow** | 1. Requester chooses delete option on task <br> 2. System asks Requester to confirm <br> 3. Requester confirms or cancels <br> 4. System deletes task  |
| **Exceptions** | 4.1 System fails to delete task  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

---
### Task Details

---
US 02.01.01
As a task requester or provider, I want to view all the details for a given task, including its title, description, status, and lowest bid so far (if any).
##### Use Case 5: View All Details of Task  
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | View Details of a task |
| **Trigger** | User chooses to view details of task |
| **PreCondition** | List of tasks available for user |
| **PostCondition**| On success, details of a task given to the user |
| **Flow** | 1. User selects task from list <br> 2. System get details of task <br> 3. System displays details of task  |
| **Exceptions** | 2.1 Database fails to retrieve details <br> 2.2 Details are not displayed | 
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

---
US 02.02.01
As a task requester or provider, I want a task to have a status to be one of: requested, bidded, assigned, or done.
##### Use Case 6: Task Status as; requested, bidded, assigned, or done  
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | Have task status as requested, bidded, assigned, or done |
| **Trigger** | There is a task |
| **PreCondition** | There is a task  |
| **PostCondition**| On success, the task status is either requested, bidded, assigned, or done |
| **Flow** | 1.User selects to insert a task <br> 2. System prompts for details <br> 3. User enters details <br> 4. System inserts task into list |
| **Exceptions** | 3.1 User does not set the status <br> 3.2 User does not set the status to either requested, bidded, assigned, or done <br> 4.1 System fails to save item  | 
| **Includes**| Add tasks |
| **Extends** | |
| **Related Artifacts** | |


Bidded means at least one provider bidded on the task.

---
### User Profile

---
US 03.01.01
As a user, I want a profile with a unique username and my contact information.
##### Use Case 7:   Unique Profile for User
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | Profile has unique username and contact information |
| **Trigger** | User creates an account |
| **PreCondition** | User has an account |
| **PostCondition**| User has a unique username and profile including contact information |
| **Flow** | 1. User selects create account <br> 2. System displays create account page <br> 3. User enters information <br> 4. System creates users account |
| **Exceptions** | 3.1 User enters invalid information <br> 3.2 System asks user to re-enter information  | 
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

---
US 03.02.01
As a user, I want to edit the contact information in my profile.
##### Use Case 8:  Edit Contact Information
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | Edit contact information in profile |
| **Trigger** | User chooses to edit profile |
| **PreCondition** | User has an account |
| **PostCondition**| On success, contact information in profile is updated |
| **Flow** | 1. User selects to update profile <br> 2. System prompts user to edit profile information <br> 3. User inputs new contact information <br> 4. System updates and displays new profile contact information  |
| **Exceptions** | 2.1 User cancels edit <br> 2.2 System closes and does not edit data <br> 4.1 System fails to save new data | 
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

---
US 03.03.01
As a user, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.
##### Use Case 9: Retrieve User Information
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | Retrieve usernames contact information |
| **Trigger** | User selects a username |
| **PreCondition** | Username is displayed and has account |
| **PostCondition**| On success, system retrieves usernames contact information |
| **Flow** |  1.User clicks on username <br> 2. System shows usernames contact information |
| **Exceptions** | 1.1 Username does not exist  | 
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

---
### Searching

---
US 04.01.01
As a task provider, I want to specify a set of keywords, and search for all tasks, with status: requested or bidded, whose description contains all the keywords.
##### Use Case 10:  Search for Tasks  
|  Category | Description |   
|---|---|  
| **Participating Actors** | Provider |
| **Goal** | Find all tasks with descriptions that contains the keyword(s) |
| **Trigger** | Provider searches for keyword(s) |
| **PreCondition** | There are pre-existing tasks |
| **PostCondition**| Provider has a list of tasks matching their keyword(s) |
| **Flow** | 1. Provider clicks on search button <br> 2. System prompts provider to enter keyword(s)<br> 3. Provider enters keywords<br> 4. System shows tasks with matching keyword(s) |
| **Exceptions** | 4.1 System fails to return tasks <br> 4.2 Their are no Tasks that match the keyword(s)| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

---
US 04.02.01
As a task provider, I want search results to show each task with its task requester username, title, status, lowest bid so far (if any).
##### Use Case 11: Search Results Show Task Requester username, title, status, and lowest bid   
|  Category | Description |   
|---|---|  
| **Participating Actors** | Provider |
| **Goal** | Display tasks with its task requester username, title, status, and lowest bid |
| **Trigger** | Provider sends a search request  |
| **PreCondition** | Search matches a task |
| **PostCondition**| On success, system displays tasks with requester username, title, status, and lowest bid |
| **Flow** | 1. Provider searches for a task <br> 2. System displays tasks with task requester username, title, status, lowest bid so far |
| **Exceptions** | 2.1 No tasks were found | 
| **Includes**| Search Tasks |
| **Extends** | |
| **Related Artifacts** | |

---
### Task Bidding

---
US 05.01.01
As a task provider, I want to make a bid on a given task with status: requested or bidded, using a monetary amount.
##### Use Case 12: Bid on task
|  Category | Description |   
|---|---|  
| **Participating Actors** | Provider |
| **Goal** | Make a bid on a task |
| **Trigger** | Provider chooses to place a bid on task |
| **PreCondition** | Provider wants to bid on task with status bidded or requested |
| **PostCondition**| Provider places bid on task  |
| **Flow** | 1. Provider chooses to place a bid on a task <br> 2. System prompts provider to enter monetary amount <br> 3. Provider enter monetary amount <br> 4. System places bid on task  |
| **Exceptions** | 3.1 Provider doesn't provide a valid monetary value <br> 3.2 System notifies provider that input was incorrect  | 
| **Includes**|  |
| **Extends** | Task Status as; requested, bidded, assigned, or done |
| **Related Artifacts** | |

---
US 05.02.01 (revised 2018-02-14)
As a task provider, I want to view a list of tasks that I have bidded on, each with its task requester username, title, status, lowest bid so far, and my bid.
##### Use Case 13: List tasks that I have bidded on
|  Category | Description |   
|---|---|  
| **Participating Actors** | Provider, Requester | <!-- Chose to include Requester because we need their information -->
| **Goal** | Provider views list of tasks they have bid on, and the appropriate information related to it. |
| **Trigger** | Provider requests to view tasks |
| **PreCondition** | Provider has bid on a task |
| **PostCondition**| Provider has a list view of tasks |
| **Flow** | 1. Provider requests to view tasks <br> 2. System pulls to database to view task information <br> 3. System displays list of tasks |
| **Exceptions** | 2.1 System cannot connect to database. <br> 3.1 There are no tasks to display. | 
| **Includes**|  |
| **Extends** | View All Details of Task |
| **Related Artifacts** | |

---
US 05.03.01
As a task requester, I want to be notified of a bid on my tasks.
##### Use Case 14: Notified when there's a bid on my task
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester, Provider |  <!-- We need provider to bid on task -->
| **Goal** | Notified of bids on Requester's tasks |
| **Trigger** | A Provider has bid on a Requester's task |
| **PreCondition** | 1. A Requester has created a task |
| **PostCondition**| 1. Requester has been notified of bid <br>|
| **Flow** | 1. Provider bids on task <br> 2. System register task <br> 3. System notifies Requester of bid |
| **Exceptions** | 1.1 Task does not exist <!-- possibly due to deletion by Requester --> <br> 2.1 System fails to register bid | 
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

---
US 05.04.01
As a task requester, I want to view a list of my tasks with status bidded, each having one or more bids.
##### Use Case 15: View list of tasks with status bidded
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester |
| **Goal** | Requester views a list of tasks that have bids on them |
| **Trigger** | Requester requests to view tasks |
| **PreCondition** | Requester has tasks |
| **PostCondition**| Requester has a list view of tasks |
| **Flow** | 1. Requester logs into app<br> 2. Requester requests tasks with bids <br> 3. System pulls tasks with bids from database <br> 4. System displays tasks with bids |
| **Exceptions** | 3.1 System cannot connect to database<br> 4.1 There are not tasks with bids | 
| **Includes**|  |
| **Extends** | View All Details of Task |
| **Related Artifacts** | |

---
US 05.05.01
As a task requester, I want to view the bids on one of my tasks.
##### Use Case 16:  View the bids on a task
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester |
| **Goal** | View the bids on a specific task |
| **Trigger** | Requester Clicks on task |
| **PreCondition** | Requester has created a task |
| **PostCondition**| Requester now views his task |
| **Flow** | 1. Requester clicks on Task <br> 2. System pulls list of bids of the task from database <br> 3. System displays bids |
| **Exceptions** | 2.1 System can't connect to database <br> 3.1 Task has no bids   | 
| **Includes**|  |
| **Extends** | View All Details of Task |
| **Related Artifacts** | |

---
US 05.06.01
As a task requester, I want to accept a bid on one of my tasks, setting its status to assigned, and clearing any other bids on that task.
##### Use Case 17: Accept bid on task, clearing any other bid
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester |
| **Goal** | Accepting bid on a task, and changing the its status to assigned while clearing all other bids |
| **Trigger** | Accepting a bid |
| **PreCondition** | There are bids on the task; There is a pre-existing tast |
| **PostCondition**| There is an assigned bid on the task, and all other tasks are deleted |
| **Flow** | 1. Requester clicks on task <br> 2.Requester accepts bid <br> 3. System sets bids status to assigned <br> 4. System deletes all other bids on task <br> 5. System displays only bid with status set to assigned |
| **Exceptions** |  | 
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | Task Status as; requested, bidded, assigned, or done |

---
US 05.07.01
As a task requester, I want to decline a bid on one of my tasks.
##### Use Case 18: Decline bid on task
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester, Provider | <!-- We need Provider to be notified -->
| **Goal** | Requester declines bid |
| **Trigger** | Requester declines bid |
| **PreCondition** | Requester has a task with bids on it |
| **PostCondition**| Requester has a task with all bids except those that were declined  |
| **Flow** | 1. Requester clicks on bid <br> 2. Requester declines bid <b> 3. Provider is notified of declined bid <br> 4. Bid is deleted |
| **Exceptions** | 3.1 System cannot find Provider account | 
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | Task Status as; requested, bidded, assigned, or done |

---
### Task Assigned

---
US 06.01.01
As a task provider, I want to view a list of tasks I am assigned, each task with its task requester username, title, status, and my accepted bid.
##### Use Case 19: List tasks assigned
|  Category | Description |   
|---|---|  
| **Participating Actors** | Provider, Requester | <!-- Included Requester because we need their informtation -->
| **Goal** | View a list of tasks with requesters username, task title, status, and accepted bids |
| **Trigger** | Provider requests assigned tasks |
| **PreCondition** | Provider has been assigned a task |
| **PostCondition**| Provider views a list of tasks they've been assigned |
| **Flow** | 1. Provider requests task that they have been assigned <br> 2. System pulls those tasks from database <br> 3. System displays list of tasks |
| **Exceptions** | 2.1 System can't connect to database <br> 3.1 There are no tasks to display | 
| **Includes**|  |
| **Extends** | View List of Tasks |
| **Related Artifacts** | |

---
US 06.02.01
As a task requester, I want to view a list of my tasks with status: assigned, each task with its task provider username, title, status, and accepted bid.
##### Use Case 20: View list of my tasks with status assigned 
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester, Provider | <!-- Included Provider because we need to know their information -->
| **Goal** | Requester views a list of tasks that have been assigned to a Provider, and each task has the providers username, as well as its title, status and accepted bid |
| **Trigger** | Requester searches for task with status: assigned |
| **PreCondition** | Requester has tasks that have been assigned to provider |
| **PostCondition**| Requester has a list view of tasks that have been assigned |
| **Flow** | 1. Requester searches for tasks that have been assigned <br> 2. System pulls tasks that have been assigned to database <br> 3. System displays requested tasks  |
| **Exceptions** | 2.1 System cannot connect to database <br> 3.1 There are no tasks to display | 
| **Includes**|  |
| **Extends** | View List of Tasks |
| **Related Artifacts** | |

---
### Task Done

---
US 07.01.01
As a task requester, I want to set a task with status: assigned to have status: done, when it is completed.
##### Use Case 21:  Set task status to done
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester |
| **Goal** | Set task status to done |
| **Trigger** | Requester chooses to change task status |
| **PreCondition** | Task has been completed |
| **PostCondition**| Task status is set to done |
| **Flow** | 1. Requester chooses to set task status <br> 2. System prompts for task status <br> 3. Requester inputs task status <br> 4. System changes task status |
| **Exceptions** |  3.1 Requester inputs invalid status <br> 3.2 System displays error | 
| **Includes**|  |
| **Extends** | Edit Details of Task |
| **Related Artifacts** | |

---
US 07.02.01
As a task requester, I want to set a task with status: assigned to have status: requested, when it is not completed.
##### Use Case 22: Set task status to requested
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester |
| **Goal** | Set task status to requested when its not completed |
| **Trigger** | Requester chooses to change task status  |
| **PreCondition** | A task with bids on it |
| **PostCondition**| A task that is in the process of being completed |
| **Flow** | 1. Requester chooses to change tasks status <br> 2. System prompts user to enter status <br> 3. Requester inputs <br> 4. System changes tasks status   |
| **Exceptions** | 3.1 Requester inputs invalid status <br> 3.2 System displays error | 
| **Includes**|  |
| **Extends** | |
| **Related Artifacts** | |

---
### Offline behavior

---
US 08.01.01
As a task requester, I want to add or edit tasks while off the network, and have these changes synchronized once I regain connectivity.
##### Use Case 23: Add or edit tasks while offline
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester |
| **Goal** | Adding or editing tasks while off network, and have it sync once connected |
| **Trigger** | Requester chooses to add or edit a task while off the network |
| **PreCondition** | System is off network |
| **PostCondition**| A task is edited or added once connectivity is re-established |
| **Flow** | 1. System is off network <br> 2. Requester chooses to add or edit task <br> 3. System saves requesters actions <br> 4. System connectivity is re-established <br> 5. System uploads new information to database |
| **Exceptions** | 2.1 System tries connecting online <br> 3.1 Information is not saved <br> 5.1 System fails to upload new information | 
| **Includes**| Add Task, Edit Details of Task, Delete Task |
| **Extends** | |
| **Related Artifacts** | |

---
### Photographs

---
US 09.01.01
As a task requester, I want to optionally attach one or more photographs as further viewable details to a task of mine.
##### Use Case 24: Attach photos
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester |
| **Goal** | Attach photos to task |
| **Trigger** | Requester indicates when creating task they want to attach photos|
| **PreCondition** | Requester has photo to add to task |
| **PostCondition**| Task is created with photos attached to it |
| **Flow** | 1.Requester indicates they would like to attach a photo <br> 2. System prompts user to upload a photo <br> 3. Requester chooses photos from a file <br> 4.System attaches photo to the task |
| **Exceptions** | 4.1 Photo exceeds max size limit <br> 4.2 System displays error <br> System prompts user to enter attach a different photo <br> 4.4 Requester responds | 
| **Includes**|  |
| **Extends** | Add task |
| **Related Artifacts** | |

---
US 09.02.01
As a task requester or provider, I want to view any attached photograph for a task.
##### Use Case 25: View attached photo
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | View photos in a task |
| **Trigger** | User indicates they want to view photos in task |
| **PreCondition** | Task has attached photos |
| **PostCondition**| System displays photo(s) to the user |
| **Flow** | 1. User selects photos in the task <br> 2. System displays photos |
| **Exceptions** | 2.1 There are no photos attached to the task <br> 2.2 System displays error that no photo exists | 
| **Includes**| |
| **Extends** | View details of task |
| **Related Artifacts** | |

---
US 09.03.01
As a sys admin, I want each photograph to be under 65536 bytes in size.
##### Use Case 26: Restrict photo size
|  Category | Description |   
|---|---|  
| **Participating Actors** | System Admin, User |
| **Goal** | Photos are restricted to max 65536 bytes |
| **Trigger** | User wants to attach a photo into a task |
| **PreCondition** | System only allows photos of size less than 65536 bytes |
| **PostCondition**| The photo will be restricted to 65536 bytes |
| **Flow** | 1. User wants to attach a photo <br> 2. System verifies size of photo is less than 65536 bytes |
| **Exceptions** | 2.1 System cannot detect photo size <br> 2.2 System displays error | 
| **Includes**| Attach Photos |
| **Extends** |  |
| **Related Artifacts** | |

---
### Geolocation and Maps

---
US 10.01.01
As a task requester, I want to specify a geo location on a map as further viewable details to a task of mine.
##### Use Case 27:  Add geo location to task
|  Category | Description |   
|---|---|  
| **Participating Actors** | Requester |
| **Goal** | Specify geo location for more details on task |
| **Trigger** | Requester creates a task |
| **PreCondition** | User wants to create a task with geo location in details |
| **PostCondition**| New task has geo location assigned to it |
| **Flow** | 1. Requester sets task details with geo location <br> 2. System creates task  |
| **Exceptions** | 2.1 System recognizes invalid geo location <br> 2.2 Prompts provider to re-enter details  | 
| **Includes**| Add task |
| **Extends** | |
| **Related Artifacts** | |

---
US 10.02.01
As a task requester or provider, I want to view any geo location for a task, on a map.
##### Use Case 28:  View geo location of task
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | Display tasks geo location on a map |
| **Trigger** | User chooses to view geo location of task |
| **PreCondition** | Task has a valid geo location |
| **PostCondition**| Map is displayed with task geo location |
| **Flow** | 1. User chooses to view task geo location details <br> 2. System displays map with geo location |
| **Exceptions** | 2.1 System cannot get task geo location <br> 2.2 System displays error message | 
| **Includes**| View all details of task |
| **Extends** | |
| **Related Artifacts** | |

---
US 10.03.01
As a task provider, I want to see a map of all tasks (that have locations), with status: requested or bidded, that are within 5 km of my current location.
##### Use Case 29: See map of all tasks
|  Category | Description |   
|---|---|  
| **Participating Actors** | Provider |
| **Goal** | Provider wants to find tasks within 5km of current location |
| **Trigger** | Provider searches for tasks with a certain distance |
| **PreCondition** | Tasks have geo location |
| **PostCondition**| Map of tasks is displayed for provider |
| **Flow** | 1. Provider indicates they want tasks within a certain distance <br> 2. System displays map with tasks withing the distance  |
| **Exceptions** | 2.1 System cannot get providers location <br> 2.2 Display message saying their location cannot be found | 
| **Includes**|  |
| **Extends** | Search for tasks |
| **Related Artifacts** | |

---
### "Wow" Factor
* Having a rating system for once a task has been completed, the requester can rate the provider. This rating would then be visible in the users profile as an average of all the ratings received.