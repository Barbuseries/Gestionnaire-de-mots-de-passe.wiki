Welcome to Gestionnaire-de-mots-de-passe!

Project display

Many services require a password as well as a login such as e-mail services, banks, social networks and much more. To be effective, each password must be unique and not trivial, but this is virtually impossible because it would be too difficult to remember.
For this, we decided to develop a personal information manager. With this manager, you just have to retain a master password in order to access all the information that you have been able to put in this manager such as your passwords, login, url ...
The title of our project was to develop a personal information manager based on a system of encrypted text files, accessible from the command line of a Linux terminal in a simple and elegant way, while offering all the required functionalities.
We therefore developed this manager in Python language because this language allows a fast prototyping, it is very present on Linux and especially it contains many cryptographic libraries.
To accompany this manager, we decided to develop a password generator to give an additional option to users.

You will find more details about the information manager and the password generator in the documentation of the code.

Database

To go even further, we decided to use an SSH server to store our data. So we transform one of our computers into an SSH server. The problem is that all folders of all users are in the same place on the server and all folder and file names are encrypted. To remedy this, we decided to set up a database placed on this server. This database contains a column with the link pointing to each encrypted file of each user, a column containing the login / password pair hash of the user to whom the file belongs and an id column. This database is not yet complete. Indeed, we had assumed that when the user logged in, we would have sent all the files belonging to him, we would have deleted these files from the database and then we would push the updated files once the activity Of the finished user. This is a problem because if there is a problem during the transmission of the files and the deletion in the database has already been done, the files are lost. Why not do an update of files rather than delete them and post them again, you will say. And because mainly because several files are attached to the same user, it is complicated to find which file was where. We should find a way to remedy this, or modify the file directly to writing rather than at the end of the session.

Conclusion

The points that remain to be developed are thus:
- the finalization of the integration of the database
- the amplification of the dictionary search possibilities for the password tester
- the improvement of category creation
- signature of programs