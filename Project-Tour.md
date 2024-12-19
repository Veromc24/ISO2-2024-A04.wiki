# Project Tour
As the amount of content in our wiki seems a bit overwhelming, with 20 pages in total, a “Project Tour” page seems appropriate. It provides a clear overview of our project, the process that brought us to this point, the decisions made, and the errors encountered along the way.

## First Steps
When the project first started, the freedom we were given was so vast that we didn’t know where to begin. So, we took it step by step, expecting to make mistakes and redo certain things.

Our first step was to create a list of functional requirements, which was straightforward since the problem statement provided a list that has remained largely unchanged from the beginning. The only addition was a login feature to access the system.

_[Functional Requirements](https://github.com/Veromc24/ISO2-2024-A04/wiki/Functional-Requirements)_

After that, discussions began about the components, including clients and servers, and how many applications we would need. To better organize the team and gain a clearer understanding of the tasks ahead, we analyzed the relationships and dependencies between the functional requirements. We also created a diagram to represent these connections.

![diagramaRequisitos](https://github.com/user-attachments/assets/18b9a2e6-0789-4bc0-bebe-11377d3d6e05)
### Moving on from Functional Requirements.

Taking into account which requirements had more dependencies, we assigned priorities from 1 to 4 based on risk, with 1 representing the highest priority.
_[Functional Requirements Glossary](https://github.com/Veromc24/ISO2-2024-A04/wiki/Functional-Requirements-Glossary)_
After completing this, the mapping from Functional Requirements to Use Cases followed a 1:1 ratio.

The IDs we initially used followed the format FR.ID.OWNER.VERSION, where the owner could be "general," "data stakeholder," or similar. For Use Cases, the format remained the same, but "FR" was substituted with "UC."

_[Functional Requirements Mapping to Use Cases](https://github.com/Veromc24/ISO2-2024-A04/wiki/Functional-Requirements-Mapping-to-Use-Cases)_


This decision was made fairly early on, when our understanding of versioning was limited. A few weeks before the end of the sessions, it was explained to us again, and we updated to the final version:  

The version format is structured as `M.m.P`:  
- **M** (Major): Represents a whole version.  
- **m** (Minor): Indicates new versions following updates.  
- **P** (Patch): Used for error corrections.  

After learning more about components, we realized the version part of the IDs was not strictly necessary. However, since it had been used throughout the entire Visual Paradigm file, changing it proved tricky and disrupted the new diagrams we had created. We ultimately decided to leave it as a reminder of the importance of fixing errors promptly; otherwise, it can create a significant mess. 

## PUD Plannification.

With that completed, we took a break from working on use cases and functional requirements and shifted our focus to planning the project using PUD.

Our initial proposal, created during the first part of the theoretical work, lacked several critical elements needed to properly monitor the development of a project. In the updated version, we addressed those shortcomings.

To start, we removed some unnecessary requirements that had been added. For example, we initially had a separate login requirement for each user type, which was not the most adequate approach, as inheritance could have been applied instead.

Next, we realized that even if we knew how many hours a use case required, we couldn’t accurately assess the project's progress without tracking how much of that work had actually been completed. To address this, we created a table to track the imputation of hours and compare it to the expected hours. This table also included the budget spent, helping us better evaluate the state of the project.

_[Page 3 of this Google Spreadsheet](https://docs.google.com/spreadsheets/d/1-tlKGDvtq1Z8Bmrp-Og5T7a-8hTlR2yfy2b-DaZR-XY/edit?gid=585076607#gid=585076607 )_

That was fixed and our PUD planning was coming along.

_[Planning Decisions and Justification](https://github.com/Veromc24/ISO2-2024-A04/wiki/Planning-Decisions-and-Justifications-(PUD))_ 

_[Project Planning](https://github.com/Veromc24/ISO2-2024-A04/wiki/Project-Planning)_

As we finally had a plan to follow, things seemed promising—or so we thought. We hadn’t fully grasped how to adhere to the PUD planning, as we were accustomed to working in a more flexible and sequential manner. This new approach required a significant shift in our mindset.

To put it simply, instead of following the RADIT phases (Requirements, Analysis, Design, Implementation, Testing) in a linear sequence, we initially planned to complete all the requirements for every use case first, then move on to analysis, and so on. This approach was clearly flawed, and we quickly recognized our mistake after one of the laboratory sessions.

During the week of 04/11/2024, we focused on creating all the use case diagrams for every use case. Fortunately, this was an easy fix. We revisited our agenda and adjusted it to an iteration-oriented approach, where each person would be responsible for one iteration per week and would commit their diagrams accordingly.

The final version:  _[Pages 1](https://docs.google.com/spreadsheets/d/1-tlKGDvtq1Z8Bmrp-Og5T7a-8hTlR2yfy2b-DaZR-XY/edit?gid=901153989#gid=901153989)_ _[and 2 of this Google SpreadSheet](https://docs.google.com/spreadsheets/d/1-tlKGDvtq1Z8Bmrp-Og5T7a-8hTlR2yfy2b-DaZR-XY/edit?gid=1815101156#gid=1815101156)_

## From Chaos to Coordination: GitHub’s Role in Our Project
A GitHub functionality that proved invaluable to us was the Issues feature. Each week, the coordinator would create an issue for that week’s workload, and every team member would comment on it to inform the coordinator when their part was completed. Most discussions about the tasks were also held within the corresponding issue.

While the secondary functionality of assigning specific team members to issues wasn’t used as much in this phase—since everyone was generally an assignee—it became very useful in the Testing repositories. There, the coordinator could assign specific parts of the exercise to each pair, streamlining the process significantly.

_[Example of an issue]( https://github.com/Veromc24/ISO2-2024-A04/issues/3)_

Regarding Visual Paradigm, some of us faced significant challenges due to unusual errors while using the tool. To address this, a GitHub branch was created to prevent file corruption, allow the coordinator to monitor when each teammate completed their assigned workload, and maintain a remote backup of the file.

## Visual Paradigm in Action

<br><br>

Speaking of diagrams, traceability was a crucial aspect of our project, as it demonstrated the iterative and incremental approach we had learned to adopt.

![trazeability](https://github.com/user-attachments/assets/1a607096-d1fc-43bd-8d2c-5e986821ac70)

<br><br><br>

Our diagram process to apply software engineering followed this sequence:

**Use Case Diagram** → **Analysis Model (Static)** *(Analysis Diagram)* → **Analysis Model (Dynamic)** *(Communication Diagram)* → **Class Diagram** (for code generation)  

![diagram_structure](https://github.com/user-attachments/assets/cc5f98f6-81b3-472e-8366-766518d9e567)
<br><br>

For our class diagrams we have the 3 layers:
<br>
![Captura de pantalla 2024-12-16 203526](https://github.com/user-attachments/assets/328787b1-ee9a-487f-b8c6-d92e6d30bad2)

<br><br><br>

We take the Functional Requirement: `Assign tasks to stakeholders via a ticketing system` `FR.20.DO.1.0.0`
- We started with our use case diagram:
![Captura de pantalla 2024-12-16 203250](https://github.com/user-attachments/assets/8a718b38-c024-4e3a-9732-ae097d70a214)
- Followed by an static analysis one:
![Captura de pantalla 2024-12-16 203358](https://github.com/user-attachments/assets/8d67bb7c-b532-41f8-8527-009473e852f3)
- After that, a communication follows:
![Captura de pantalla 2024-12-16 203414](https://github.com/user-attachments/assets/87eb2890-bc32-4705-af1b-a2ef72e8197d)
- Last before the code generation, a class diagram:
![Captura de pantalla 2024-12-16 203435](https://github.com/user-attachments/assets/b7d97009-1fe5-4b0f-885d-80d56be2f5a5)


## Components and code generation
This takes us to the components. Our components were made up of functional requirements that shared common key functionality.

_[Page 4 of the Google Spreadsheet](https://docs.google.com/spreadsheets/d/1-tlKGDvtq1Z8Bmrp-Og5T7a-8hTlR2yfy2b-DaZR-XY/edit?id=216823072#gid=216823072)_


At this point, to generate the code, we had to decide which components would be part of the **client** and which would be part of the **server**.  

**Client Branch**  
These components primarily involve user interaction, visualization, and processes that occur on the front-end (presentation layer).  
- **Client Branch:** C1, C4, C5, C7, C9, C14, C18  

**Server Branch**  
These components mainly handle back-end processing, database management, and security.  
- **Server Branch:** C2, C3, C6, C8, C10, C11, C12, C13, C15, C16, C17  

As we were dealing with clients and servers, in theory, we should have had **three clients**: one for desktop, one for web pages, and one for mobile applications. However, as discussed in the lesson on **14/11/2024**, most of us did not make this distinction and were allowed to choose one, as long as it was specified. In our case, we chose a **desktop client**.  

On the corresponding page in the Excel file, you can see our component organization and find links to the commits that fulfill each part of the component. Unfortunately, some team members sometimes did not name commits or comments in issues correctly. To address this, I made sure to include only the code generation parts, aligning the names with the entries in the Google spreadsheet.  

Additionally, the versions were updated and checked to maintain a form of **version control**.

Finally, the last page of the Excel file served as a guide for the team, outlining **who was responsible for code generation** and providing a **global view of the relationships** between functional requirements, use cases, iterations, and components.  

As mentioned earlier, many team members encountered issues with the **Visual Paradigm** tool when generating code, creating diagrams, or updating the `.vpp` file. In such cases, another team member stepped in to complete these tasks. However, since the diagrams were already created by the original member, the process was not too arduous.  

When a component was fully developed, it was merged into either the **client or server branch**. The **main branch** only contained the overall project structure, while the **client and server branches** were created as extensions from it.

_[Page 5 of the Google Spreadsheet](https://docs.google.com/spreadsheets/d/1-tlKGDvtq1Z8Bmrp-Og5T7a-8hTlR2yfy2b-DaZR-XY/edit?id=1235364965#gid=1235364965 )_

![gitflow](https://github.com/user-attachments/assets/377877fc-fb62-411a-8e1d-a9b6b3d8f0f2)

_As a little disclaimer, some of the teammates used github for the first time during this project so we ask of you to turn a blind eye for the many mistakes of commits done in the wrong place and similar things ;)_ Also at the beginning, some branches were created that at the end ew did not use as our understanding of the project changed as the lessons took place. The components brances C1, C2, ... were meant to grow from Client/Server but the github web decided not to.  

### Conclusion

Throughout the project, we followed a structured, step-by-step approach, tackling challenges as they arose. Tools like **GitHub** and **Visual Paradigm** were essential, despite occasional difficulties. Weekly meetings, with detailed **reports in the project wiki**, kept the team aligned and accountable.  

Our experience emphasized the importance of planning, traceability, and adaptability, reinforcing key lessons in teamwork and software development that will benefit our future projects.

_This is a narrated and more interesting version of the [Project Diary](https://github.com/Veromc24/ISO2-2024-A04/wiki/Project-Diary)_

Pages not mentioned but done:
- _[Essential Quality Characteristics and Integration into Development](https://github.com/Veromc24/ISO2-2024-A04/wiki/Essential-Quality-Characteristics-and-Integration-into-Development)_
- _[Self-assestment](https://github.com/Veromc24/ISO2-2024-A04/wiki/Self%E2%80%90assessment)_ (our **humble** opinion)
- _[Course Assessment](https://github.com/Veromc24/ISO2-2024-A04/wiki/Course-Assessment)_
- _[Testing Repositories](https://github.com/Veromc24/ISO2-2024-A04/wiki/Testing-Repositories)_
- The meeting reports

