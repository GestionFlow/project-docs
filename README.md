# Problem Statement

When I worked in hackathons and team events, I often saw tasks being mismanaged, with no clear visibility on who was doing what.
Tools like Jira or Trello felt either too heavy or not tailored for our fast-paced, small-team collaboration needs.
I wanted to build a platform where I could create, assign, and track issues in real time with customizable workflows and dashboards.

# Target Users

My platform is designed for college clubs, event managers, startups, and community groups like NGOs who struggle with organizing tasks smoothly. I want to give them a simple yet powerful way to assign, track, and collaborate on issues in real time without the complexity of heavy project management tools.

* **ChatGPT Prompt Link**
    * https://chatgpt.com/share/68b1b1e4-f91c-8006-87d9-1171e77f1688

# Core Features

* **Task & Issue Management**
    * Tasks as issues, with subtasks and customizable templates.
    * Rich metadata (title, dept, complexity, priority, start/end dates, duration).
    * Pre-scheduled tasks that activate automatically.
    * Status changes logged as comments.

* **User Roles & Permissions**
    * Hierarchy: Head/Organizer → Leads → Volunteers.
    * Role-based permissions for creating, assigning, editing, deleting.

* **User Dashboards**
    * Personalized view of todo, in Progress, In Review, Done.
    * Progress tracking, performance metrics, and weekly breakdowns.

* **Search & Filters**
    * Search by task name, description, department, assignee, status, priority, complexity, or dates.
    * Track user productivity with queries.

* **User Profiles**
    * Show completed tasks, complexity handled, productivity stats, and department contributions.
    
* **Collaboration & Communication**
    * Comments, mentions, group chats, direct messaging.
    * Voice/Video calls integrated.

* **Location Tracking**
    * Location permission required on app launch.
    * Heads/Leads can view volunteer locations for smart task allocation.
    * “Who is nearby” check for coordination.

* **Voice Commands**
    * Create and update tasks using voice.
    * Assign tasks by speaking assignee’s name.

* **Additional Enhancements**
    * Notifications for deadlines and updates.
    * Analytics & auto-generated reports. (Weekly, Biweekly, Monthly club report)
    * Calendar sync (Google/Outlook).
    * Gamification (leaderboards, badges)(Optional).
    * Offline mode with local caching.
    * Keyboard Shortcuts


# UI

* **Link Project UI**
   * https://copilot.uxmagic.ai/preview/project/68a8539a7e697d15cad7ccfc
   * https://copilot.uxmagic.ai/copilot/68a97e0a7e697d15cad991ae

* **Dashboard**

   ![Dashboard](UI/Dashboard.png)

* **Login**

    ![Login Screen](UI/Login.png)

* **Signup**

    ![Signup Screen](UI/Signup.png)

    > The current Signup screen design is missing the **Sign Up** button.  
    > It should be placed below the agreements section (similar to the Login screen’s **Sign In** button).


* **Kanban**

   ![Kanban Screen](UI/Kanban.png)

* **Chat**

   ![Chat Section](UI/Chat_Area.png)

* **Task-Creation-PopUp**

   ![Task Creation PopUp](UI/Task-Creation-PopUp.png)


# Architecture

* **Microservice**

* **ER Diagram** (For Database)

    ![ER Diagram](./architecture/ER_Diagram.png)
