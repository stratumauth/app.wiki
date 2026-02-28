Stratum does **not have permission to access the Internet** and does not implement any Cloud sync functionality.

If you wish to save your Stratum backups to a WebDAV server, the "Auto Backup" can be used in conjunction with [DAVx5](https://www.davx5.com/) to enable this.

DAVx5 is a FOSS WebDAV tool that allows you to synchronise contacts, calendars, TODO lists and, allows you to create WebDAV mounts.

### Step 0: Download and install DAVx5

DAVx5 can be downloaded using any of the official channels (Google Play, F-Droid, etc.):

[https://www.davx5.com/download](https://www.davx5.com/download)

### Step 1: Create a WebDAV mount

Open DAVx5 and open the menu, go to the "WebDAV mounts" page.

<img width="360" height="800" alt="DAVx5 Home screen" src="https://github.com/user-attachments/assets/1bfc16fc-5b8e-41df-a3e7-b507758c9f7f" />

<img width="360" height="800" alt="DAVx5 WebDAV mounts" src="https://github.com/user-attachments/assets/26d5759a-e335-4622-89d5-0dd1f275d6f9" />

<img width="360" height="800" alt="Creating a WebDAV mount" src="https://github.com/user-attachments/assets/8de6e4af-1fa6-479b-a3e0-63800de42cef" />

Step up the mount using your WebDAV server information and credentials.

### Step 2: Configure Auto Backups in Stratum

In Stratum, open the settings and select "Auto Backup". Select a backup location and in the file menu, there will a WebDAV mount entry. Select the desired folder, choose "Use This Folder", and allow permission to access files.

<img width="360" height="800" alt="Stratum Auto Backup" src="https://github.com/user-attachments/assets/9f8b1ed3-4876-4f1b-9281-9c96c7c366f4" />

<img width="360" height="800" alt="WebDAV mount location" src="https://github.com/user-attachments/assets/61e41fc0-44fc-4bfb-b5f8-af36eaf0ad10" />

<img width="360" height="800" alt="Allow access to WebDAV mount" src="https://github.com/user-attachments/assets/58067657-497a-463f-a115-eaca7844a219" />

### Step 3: Perform auto backups

Enable auto backups with the location and password of your choice. Stratum will automatically write backup files when important changes are made. DAVx5 will be notified of a new file, and will synchronise it with your WebDAV server.

<img width="360" height="800" alt="Auto backups configured" src="https://github.com/user-attachments/assets/520e031a-008a-4e12-8624-87f86f54fb9f" />

<img width="360" height="800" alt="Backup created on WebDAV server" src="https://github.com/user-attachments/assets/1866f674-bae5-4d0d-85ac-e123e32384e4" />






