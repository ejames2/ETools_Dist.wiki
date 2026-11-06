# First-Time Setup

When ETools is run for the first time, it creates a database file in the following folder:

```text
C:\Users\yourLogin\AppData\Local\ETools
```

> **Note:** Replace `yourLogin` with your Windows login name.

The database file is named:

```text
Etools.db
```

This database stores:

- Information parsed from your Elite Dangerous journal files.
- Your bookmarks.
- Other information that you enter into ETools.

## Locate Your Elite Dangerous Journal Files

Before ETools can display any data, it must locate your Elite Dangerous journal files.

When you first start ETools, the **MAIN** tab will display the following screen:

<img width="883" height="437" alt="ETools Main Screen" src="https://github.com/user-attachments/assets/5bc4ad3c-e9ef-41d2-9d96-07e0fa36f81d" />

Click the **LOCATE** button to open the standard Windows **Select Folder** dialog.

Browse to and select your Elite Dangerous journal folder. The default location is usually:

```text
C:\Users\yourLogin\Saved Games\Frontier Developments\Elite Dangerous
```

> **Note:** Your journal files may be stored in a different location depending on your installation.

> **Also** Replace `yourLogin` with your Windows login name.

After selecting the folder, ETools will confirm that the journal directory has been set. The **Find Journal Files** button will be replaced with a **Reload Database** button.

<img width="885" height="467" alt="Journal Folder Configured" src="https://github.com/user-attachments/assets/23278f66-c53b-4499-9b25-6bb3fb9deda7" />

## Build the Database

Click **RELOAD DATABASE** and wait while ETools reads your journal files and builds its database.

The initial database build may take several minutes depending on the number of journal files you have.

Once the process is complete, ETools is ready to use.