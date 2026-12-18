# MeasurePro – How to add supervisors

## Add a supervisor name in this browser version
1. Open `index.html` in Chrome or Edge.
2. Click **Admin / Add Supervisors** in the left menu.
3. Under **Add Supervisor / Team Member**, enter Full Name and Email.
4. Set **Role** to **Supervisor** and Status to **Active**.
5. Click **Add User**. The supervisor appears in the Supervisor Name dropdown on new Measurement and Manpower entries.
6. Save entries as usual. The supervisor name is also included in Excel exports.

## Important: current version is NOT live multi-user
This is a local browser prototype. Records and team members are stored in the current browser's local storage. Other computers/users will not see the names or records. There is no secure login, cloud sync, or real online status yet.

## To publish as a live multi-user website
A Firebase project must be configured with Authentication, Cloud Firestore, Realtime Database presence, Security Rules and Firebase Hosting. This requires the owner's Firebase project configuration and deployment. Do not treat the current prototype as office-wide live software.
