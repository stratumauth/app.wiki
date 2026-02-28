Stratum does **not have permission to access the Internet** and does not implement any Cloud sync functionality.

If you wish to save your Stratum backups to a WebDAV server, the "Auto Backup" can be used in conjunction with [DAVx5](https://www.davx5.com/) to enable this.

DAVx5 is a FOSS WebDAV tool that allows you to synchronise contacts, calendars, TODO lists and, allows you to create WebDAV mounts.

### Step 0: Download and install DAVx5

DAVx5 can be downloaded using any of the official channels (Google Play, F-Droid, etc.):

[https://www.davx5.com/download](https://www.davx5.com/download)

### Step 1: Create a WebDAV mount

Open DAVx5 and open the menu, go to the "WebDAV mounts" page.

![DAVx5 Home screen](https://github.com/user-attachments/assets/4919d68e-ec6d-468a-8fdc-2ca2f85db576)
![DAVx5 WebDAV mounts](https://github.com/user-attachments/assets/42a55b11-9857-41b2-8c67-d5f08508d3ac)
![Creating a WebDAV mount](https://github.com/user-attachments/assets/0dbb398e-0364-48bd-befa-9bb54dade8ab)

Step up the mount using your WebDAV server information and credentials.

### Step 2: Configure Auto Backups in Stratum

In Stratum, open the settings and select "Auto Backup". Select a backup location and in the file menu, there will a WebDAV mount entry. Select the desired folder, choose "Use This Folder", and allow permission to access files.

![Stratum Auto Backup](https://github.com/user-attachments/assets/0a3be9e9-471d-46a4-86f2-8b6249582b9c)
![WebDAV mount location](https://github.com/user-attachments/assets/6b4f4384-c163-4bd4-9317-06f64efaf704)
![Allow access to WebDAV mount](https://github.com/user-attachments/assets/6b4f4384-c163-4bd4-9317-06f64efaf704)

### Step 3: Perform auto backups

Enable auto backups with the location and password of your choice. Stratum will automatically write backup files when important changes are made. DAVx5 will be notified of a new file, and will synchronise it with your WebDAV server.

![Auto backups configured](https://github.com/user-attachments/assets/9063b18a-b2ee-44d6-8081-b4eb0d560f96)
![Backup created on WebDAV server](https://github.com/user-attachments/assets/aa2297dd-13e4-4483-b388-61f485e68bd9)





