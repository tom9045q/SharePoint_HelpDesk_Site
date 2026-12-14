# SharePoint Help Desk Site

A SharePoint Online team site I set up for an IT help desk. It has a library for troubleshooting guides, an equipment checkout list, a help desk incident tracker and role-based permissions.

## Why I built this

I wanted to see how a help desk could run out of SharePoint, so I built the pieces myself. Fixes need to be written down somewhere people can find them, equipment needs a record of who has it, and every ticket needs to be tracked until it's closed. I also set up permissions so each group only sees and changes what it should.

## What I built

### Troubleshooting guides (document library)
Folders for each support category, with versioning turned on so changes to a guide are tracked.

### IT equipment checkout (custom list)
Columns: Equipment Type (choice), Asset Tag, Assigned To, Checkout Date, Return Date and Status (Checked Out, Returned, In Repair).

Views: Active Checkouts, Overdue Returns and Available Equipment.

### Help desk incidents (custom list)
Columns: Incident Type (Hardware, Software, Network, Access, Other), Priority (Low, Medium, High, Critical), Status (Open, In Progress, Resolved, Closed), Location, Reported By, Assigned Tech, Date Reported and Description.

Views: Open Incidents (filtered by status), High Priority (filtered by priority) and By Location (grouped).

### Permissions
Owners, Members and Visitors groups at the site level, so people only get the access they need.

## Screenshots
<img width="1920" height="1080" alt="02_document_library" src="https://github.com/user-attachments/assets/8f4739c3-b38b-4054-82c8-fc3455fdd574" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/25acbf3d-5818-4723-8e02-48acd425c526" />



### Site Homepage

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f5d4341d-73e8-4c9d-9c76-c4703e36ab39" />

## What I used

I followed these Microsoft Learn modules while building it:
- Introduction to SharePoint Online
- Managing SharePoint Lists and Libraries
- SharePoint Permissions Management
