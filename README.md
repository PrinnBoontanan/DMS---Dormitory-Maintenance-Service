# DMS — Dormitory Maintenance Service

A responsive front-end prototype for reporting and tracking dormitory maintenance issues at Mahidol Wittayanusorn School (MWIT).

## Features

- Dashboard with request totals and status summaries.
- Submit maintenance requests with dormitory, room/area, category, urgency and description.
- Search requests by ID, issue or location; filter by status.
- Open a request to view its details and update its status (demo teacher workflow).
- Add progress notes to a request.
- Track requests submitted by the current demo student.
- Save requests and updates in the browser using localStorage.
- Responsive layout for desktop, tablet and mobile.

## Run locally

No build tools or dependencies are required.

1. Clone or download this repository.
2. Open `index.html` in a modern web browser.

For local development, you can also use the VS Code Live Server extension.

## Demo workflow

1. Select **New maintenance request** and submit an issue.
2. Open the new request from the request list.
3. Change its status and add a progress note in the request details.
4. Select **Track my requests** to see requests submitted as **You**.

The sample requests are fictional. This prototype does not provide real student or teacher accounts.

## Important limitations

This is currently a client-side prototype. Data is stored only in the browser profile that created it. It is not shared with other students or teachers, and clearing browser data may erase saved requests. There is no server, database, authentication, file upload, email/push notification or real-time synchronization.

The status editor demonstrates the teacher workflow; it is not protected by teacher permissions. Do not enter sensitive personal information.

## Suggested next steps

- Add a backend API and database for shared, persistent records.
- Add student and dormitory-teacher authentication with role-based permissions.
- Add image attachments and secure file storage.
- Add notifications when request status changes.
- Add real dormitory/room data and an audit history.
- Add validation, access controls, backups and deployment configuration.
