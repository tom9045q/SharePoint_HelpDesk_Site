# SharePoint Help Desk Site

A custom SharePoint Online team site designed for IT help desk operations, demonstrating site administration, custom lists, document libraries, and permission management.

## Project Overview

Built a fully functional SharePoint team site to centralize IT support resources, track equipment checkout, and manage help desk incidents. This project demonstrates practical SharePoint administration skills applicable to enterprise IT environments.

## Technical Skills Demonstrated

- SharePoint Online site creation and configuration
- Custom list design with multiple column types (Choice, Date, Text)
- Document library management and organization
- Custom view creation with filtering and sorting
- Permission management and access control
- Information architecture and site navigation

## Features Built

### 1. Document Library - Troubleshooting Guides
- Centralized repository for IT support documentation
- Organized folder structure for different support categories
- Version control enabled for documentation updates

### 2. Custom List - IT Equipment Checkout
Columns:
- Equipment Type (Choice field)
- Asset Tag (Text)
- Assigned To (Text)
- Checkout Date / Return Date (Date fields)
- Status (Choice: Checked Out, Returned, In Repair)

**Custom Views:**
- Active Checkouts
- Overdue Returns
- Available Equipment

### 3. Custom List - Help Desk Incidents
Columns:
- Incident Type (Choice: Hardware, Software, Network, Access, Other)
- Priority (Choice: Low, Medium, High, Critical)
- Status (Choice: Open, In Progress, Resolved, Closed)
- Location, Reported By, Assigned Tech (Text fields)
- Date Reported (Date/Time)
- Description (Multi-line text)

Custom Views:
- Open Incidents (filtered by status)
- High Priority (filtered by priority level)
- By Location (grouped view)

### 4. Permissions Configuration
- Configured site-level permissions
- Set up role-based access (Owners, Members, Visitors)
- Implemented least-privilege access model

## Why I Built This

Help desk work runs on three things: knowing where the fix is documented, knowing who has what equipment, and tracking every ticket until it's closed. I wanted to build all three myself in SharePoint so I understand how the pieces fit, including who should be allowed to see and change each one.

## Screenshots
<img width="1920" height="1080" alt="02_document_library" src="https://github.com/user-attachments/assets/8f4739c3-b38b-4054-82c8-fc3455fdd574" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/25acbf3d-5818-4723-8e02-48acd425c526" />



### Site Homepage

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f5d4341d-73e8-4c9d-9c76-c4703e36ab39" />


## Learning Resources

Built using Microsoft Learn modules:
- Introduction to SharePoint Online
- Managing SharePoint Lists and Libraries
- SharePoint Permissions Management
