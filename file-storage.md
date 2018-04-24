# File Storage

Manifest or Run time permissions Permissions for READ and WRITE

Some common operation
- Creating directory
- Creating file
- Deleting file
- Deleting directory

[https://developer.android.com/guide/topics/data/data-storage.html](https://developer.android.com/guide/topics/data/data-storage.html)

## Assignment - Create one activity with following buttons

*  **Create Directory** -  When clicked a new directory with name "Training" will be created in the external storage, if already present nothing will be done and display toast to user "Directory already created"

*  **Delete directory** -  When clicked a directory with name "Training" will be deleted from the external storage, if no such directory present display toast to user "Nothing to delete".
NOTE :: Directory can only be deleted if it is empty.

*  **Create File** - When clicked create one file namely "Sample_1.txt" inside the training folder, if folder not present create the folder. If file already present create new file like "Smaple_2.txt" and so on if multiple times clicked