# support-ticketing-system
 support ticketing system is a support ticketing prototype. Staff log issues with a system, team leads assign them to colleagues,  agents work each ticket through clear stages until it is resolved and closed.  It is one self-contained HTML file with no build step or backend. Data is saved in the browser, and it loads with sample users and tickets .
## Features

- **Log issues** with a title, description, category, priority, affected module, optional attachment and an auto-set due date
- **Assign and reassign** tickets, with a separate queue for unassigned ones
- **Track progress** through New, Assigned, In Progress, On Hold, In Review, Resolved and Closed, with a progress stepper on every ticket
- **Required details** at key stages: a reason for On Hold and a resolution summary before Resolved
- **Auto-close**: resolved tickets close after 3 days unless the reporter replies
- **Collaborate** with comments, internal notes visible only to staff, and a full activity timeline
- **Roles**: reporter, agent and team lead, each with different permissions
- **Views**: Kanban board with drag and drop, sortable and filterable list, calendar, timeline and an overview dashboard
- **Sidebar navigation**: Home, Inbox, All tickets, Favorites, Notifications, and a Workspace group (Overview, My tickets, Calendar, Timeline, Users, Activity, Files)
- **Favorites**: star tickets to find them quickly
- Light and dark mode, and a layout that works on phones

## Running it

Open `issuedesk.html` in any modern browser. Use the "Acting as" menu in the sidebar to switch between demo users and see each role's view. "Reset demo data" restores the sample tickets.

## Limitations

This is a prototype. Each browser keeps its own copy of the data, so it is not shared between people. A shared version needs a backend and database, and a real login to replace the user switcher.
