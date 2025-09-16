# Optimizing User Group and Role Management with Access Control and Workflows

## Project Overview
This ServiceNow project is designed to manage **projects and tasks** within an organization. It includes:

- **Project Table:** Stores project details.  
- **Task Table 2:** Stores tasks related to projects and assigns them to users.  
- **Roles:** `project_manager` and `team_member` with different access levels.  
- **Access Control (ACLs):** Restrict table and field access based on roles.  
- **Flow Designer Automation:** Automatically assigns tasks and sends notifications.

---

## Table Structure

### Project Table
| Field Name       | Type       | Description                  |
|-----------------|------------|------------------------------|
| Name            | String     | Project Name                 |
| Description     | String     | Project Description          |
| Members         | Reference  | Users assigned to the project |

### Task Table 2
| Field Name       | Type       | Description               |
|-----------------|------------|---------------------------|
| Task Name       | String     | Name of the task          |
| Assigned To     | Reference  | User assigned to the task |
| Status          | Choice     | Task Status (New, Done)  |

---

## Roles & Access

| Role             | Access                                               |
|-----------------|-----------------------------------------------------|
| project_manager  | Full access to Project Table, full access to tasks |
| team_member      | Can view tasks, only modify tasks assigned to them |

### ACLs
- **Project Table:**  
  - Read/Write → `project_manager`  
- **Task Table 2:**  
  - Read → `project_manager`, `team_member`  
  - Write → `project_manager` (all tasks)  
  - Write → `team_member` (only tasks assigned to them, script: `current.assigned_to == gs.getUserID()`)  

---

## Modules
- **Projects Module:** Visible to `project_manager`  
- **Task Table 2 Module:** Visible to `project_manager` & `team_member`  

---

## Flow Designer Automations
1. **Trigger:** Task Table 2 record creation or update  
2. **Actions:**  
   - Assign task to `team_member` or `project_manager` based on assignment  
   - Send email notification to the assigned user  
3. **Conditions:**  
   - Only trigger if task status is `New`  
   - Team_member can only be assigned tasks relevant to them  

---

## Setup Instructions
1. **Tables:** Create Project Table and Task Table 2 in Global scope (or your app scope).  
2. **Roles:** Create `project_manager` and `team_member` in **User Administration → Roles**.  
3. **Users:** Assign roles to users (e.g., Alice → project_manager, Bob → team_member).  
4. **Modules:** Assign module access to the respective roles.  
5. **ACLs:** Create ACLs for tables/fields as described above.  
6. **Flow Designer:** Enable tables for Flow Designer, create flow triggers and actions.  

---

## Testing
1. Log in as **project_manager** → should see Projects & Tasks, full CRUD access.  
2. Log in as **team_member** → should see Tasks assigned to them, limited write access.  
3. Test flow by creating a task → assigned user receives notification and task status updates automatically.  

---

## Screenshots
- **Project Table:** ![Project Table](Screenshots/Project_Table.png)  
- **Task Table 2:** ![Task Table](Screenshots/Task_Table_2.png) 
