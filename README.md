FLOWDESK
========

A team workspace, task planning, and collaboration web application built with Next.js (`flowdesk-app`)[cite: 4], designed to organize projects, team communication, role permissions, and AI-assisted workflows in one place[cite: 3, 4].


KEY FEATURES
------------
- Multi-Workspace & Hierarchy: Organize workspaces and nested/hierarchical workspace trees (`lib/workspace-tree.js`, `/app/rollup`, `/join`)[cite: 4].
- Task Planning & Views: Manage tasks across multiple views including Dashboard (`/app/dashboard`), Task Table (`components/views/TaskTable.js`), Kanban Board (`/app/board`), Calendar (`/app/calendar`), and Gantt Chart (`/app/gantt`)[cite: 4].
- Team Collaboration & Access Control: Includes channel chat (`/app/chat`), activity tracking (`/app/activity`), task comments with `@mentions` (`CommentsPanel.js`, `MentionInput.js`, `mentions.js`), notifications (`NotificationBell.js`), member management & invites (`MembersSection.js`, `InvitesSection.js`), and roles/permissions (`RolesSection.js`, `roles.js`, `lib/roles-th.js`)[cite: 4].
- AI Assistant: Dedicated assistant view (`/app/assistant`) backed by `/app/api/ai/route.js`, `lib/api-ai.js`, and `lib/ai-tools.js`[cite: 4].
- Authentication & Settings: Login flow (`/login`), profile settings (`ProfileSection.js`), and workspace settings (`/app/settings`)[cite: 4].


PROJECT STRUCTURE (`FlowDesk-main/flowdesk-app`)
---------------------------------------------
- app/              Next.js App Router pages, layouts, styles, and `/api/ai` route handler[cite: 4]
- components/       UI dialogs, task views (`TaskTable`), and collaboration modules (`collab/`)[cite: 4]
- lib/              API helpers, workspace tree logic, role definitions, and AI tool integrations[cite: 4]
- package.json      Dependencies and npm scripts[cite: 4]
- next.config.js    Next.js configuration[cite: 4]


GETTING STARTED
---------------
1. Navigate to the app directory:
   cd FlowDesk-main/flowdesk-app[cite: 4]

2. Install dependencies:
   npm install[cite: 4]

3. Configure environment variables:
   Check `flowdesk-app/README.md` and `flowdesk-app/app/api/ai/route.js` (plus any auth/database `lib/` files) for required API keys or environment variables[cite: 4].

4. Run the development server:
   npm run dev[cite: 4]


NOTES
-----
- Developed as a software engineering & team productivity project[cite: 3, 4].
- Update the setup, environment variables, and license sections above once finalized for your repository.
