# User Stories

## User

### Sign up
* As an unregistered user I want be able to create an account in order to interact with the website.
    * When I'm on the **signup page**
        * I want to enter my full name, email address and password in order to create an account.
            * When I signed up successfully
                * I want the website to log me in
            * When I sign up unsuccessfully
                * I want the website to display the sign up errors so I can try again.
                * I want to website to retain OK data so I do not have to re-enter it (except password)

### Log In
* As an unauthenticated user I want to be able to log into my account so I can have access to the website and see my tasks and projects.
    * When I'm on the login page
        * I want to enter my email address and password in order to log in.
            * When I log in successfully
                * I want the website to redirect me to the **dashboard**.
                * I want the website's sign up and log in page to be unavailable.
            * When I log in unsuccessfully
                * I want the website to display the sign up errors so I can try again.
                * I want the website to display a cleared log in form.
### Demo User
* As an unauthenticated and unregistered user I want to be able to visit the site as a guest with full functionality
    * When I click the 'Demo User' login button
        * I want the website to redirect me to the **dashboard**.
    * As a demo user, when I click the log out button
        * I want the website to redirect me to the **splash page**.
        * I want the website to remove my log in session. 
### Log Out
* As an authenticated user I want to be able to log out of my account so I can protect my account's privacy.
    * When I click the log out button
        * If I log out successfully
            * I want the website to redirect me to the **splash page**.
            * I want the website to remove my log in session.
        * If I log out unsuccessfully
            * I want the website to display the log out errors so I can try again.
## Projects/Sections
* As an authenticated user, I want to be able to create and view projects so I can organize my workflow. 
     * I will be able to create a new project from the sidebar within the application. A modal will appear that will allow me to enter the project title and description and a submit button will allow me to create the project.
          * Once created, the website will redirect me to my project dashboard. From here I will be able to edit my project within the top nav bar via a button next to my project name so I can make changes as needed, as well as delete my project if I need to scrap it.
     * Within my project dashboard will be a link to view my project kanban board so I can see all the sections of my project.
          * From the kanban board view, I will be able to click on the title of a section to edit its name so I can make changes as needed. Via a dropdown button, I will be able to delete a section so I can remove it if it's no longer needed.
          * I will be able to click and drag a section to a different part of the screen so I can rearrange the order in which it is presented on the page.

## Tasks
* As a project member, I will be able to create tasks for a project by clicking on a button within a project board section.
     * Upon clicking the button, a form will display giving me the ability to enter a task name, task description, and two optional tags (priority, status) as well as an optional due date that can be a single date or a date range.
     * Once the form is submitted, the new task will appear within the section it was created it. As a project member, I will be able to click and drag the task in order to change what section it is in so I can stay organized.
* As a task owner or assignee, I will be able to edit a task by clicking on it and opening the task detail view. Here I will be able to change all parameters of a task. 
     * As a task owner, I will be able to also unassign and reassign a task from the task detail view.
* As a task owner or assignee, I will be able to close a task by clicking on a check mark in the top left corner of the task div or clicking a 'Close' button on the task detail view.
* As a task owner, I will be able to delete a task via the task detail view by clicking a 'Delete' button.

## Comments
* As a project member, I will be able to comment on a task to provide help or insight to my team members
     * On the task detail view at the bottom will be a comment field where I can enter my comment and submit it.
          * Once the comment is submitted, as a comment owner I will be able to edit or delete the comment via a dropdown list of options that appear once a button in the right side of the comment div is clicked.

### Search
* As an authenticated user I want to be able to search for tasks and projects I am a part of in order to quickly find what I am looking for.
     * In the nav bar will be a search bar where I can enter text to search against all tasks and projects I am associated with.
          * Once a search result appears, I will be able to click on the result to redirect me to the item I am looking for so I can perform any action on a task or project that I desire to do.

## Bonus Features
### File Attachments
* As a task owner or assignee, I will be able to attach a file to a task from the task detail view.
     * I will be able to upload a file via a file attachment button in the top of the task detail view. This file will be from my computers local storage. I will be able to delete the file from the task detail view via a 'X' button next to the attachment.
     * As a project member, I will be able to download attached files via the task detail view.