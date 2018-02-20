[Home](https://class-git.engineering.uiowa.edu/swd2017/team09_swd/wikis/home)
# Final Project
# Submitted by @team09_swd
## Problem Statement
The goal of this project is to implement a multi-user chat platform in Java. This social platform should be created for individuals to come together and chat. The platform should provide an engaging user experience. You may want to differentiate your platform from other teams by providing an interactive chat experience. This is an open ended problem and the primary focus of the team is to make a platform that is compelling for your classmates to utilize. The program should impress the judges of the competitive coding competition by demonstrating use of a wide range of software design features in the application.

## Developer Documentation
**Overview**

The Chatroom program consists of eleven java classes, which include a driver for the server, a driver for the client/login page, a set of parent and inherited classes for the database queries, a class for the users, passwords, and their messages to be stored, and two classes for the server and client functionality. The server driver must be run before the client because the client needs a base to connect to. Without a server, the client connection is immediately terminated after an attempt.

**GUI Interface**

When both drivers are run, a Graphical User Interface (GUI) will display for each class, `Server` and `ChatDriver` with displays Login. These are java Swing GUIs with full functionality. The `Server` GUI contains one JTextArea to display the connections between each client that is run. When the `Login` GUI is displayed, a .png file is displayed at the top along with a JComboBox that displays the available chat rooms, JTextFields for the username and password to be entered into and two JButtons for the login and register functionality created by ActionListeners. 

The login button contains a handler that queries the database for the username and password entered in and opens the `Client` GUI window if such a user is found. The `Client` class is instantiated with a string based on the chatroom selected in the JComboBox. If the user was not found, an error appears.

The register button contains a handler that queries the database for the username and password entered. If such a user is not found, then the user is created by an insert query from the `MessageQueries` class. If the username and password fields are blank or the database was unable to be queried, an error message shows. A message shows on success to tell the user to click login.

The `Client` GUI contains one JTextField to enter the messages and one JTextArea for all messages to be displayed. The display area can be scrolled, but only vertically. The font is set and the text is set to wrap by line. Before the constructor sets the GUI, a query is run to collect all previous messages for that specific chat room. Once the GUI is visible, those messages are displayed. The enterField JTextField object contains an ActionListener to query the database table to insert the message, then call to send the data to the server and set the text back to empty.


**Server**

The `Server` class facilitates the interaction between multiple `Client` users for the application using a `ServerSocket` connection which can run multiple `SockServers`. The constructor for this class sets up the GUI interface for error checking and creates multiple dynamic ArrayLists to track any number of users for each chat room. When the server is executed, the temporary chat room is added and the threadpool is executed. 

The `SockServer` inner class implements `Runnable`. The objects instantiated from this class will become server threads each serving a different client. The `run` method attempts to get the input and output streams, then process the connection of the thread until the connection is broken and the number of `Clients` decreases. When the `SockServer` class processes the connection with the client, it processes and properly responds to the data from the client. This function has the ability to place the client in a new chat room ArrayList and/or send a message to every `Client` in a certain chatroom. The other methods in this inner class are `getStreams`, which retrieves the output streams from the connections, `waitForConnection` which waits for the connection from the `Client` threads and updates the GUI, `closeConnection` which closes the streams and sockets if the connection is meant to be broken, and `sendData` which sends messages to the connected clients. 


**Client**

The `Client` class extends JFrame to create the GUI interface and a connection with the server. To establish the connection, the `Client` class instantiates a `ClientBackground` object that will handle the alterations in regards to the host `Server`. To be able to modify the `Client` GUI while allowing the client to attempt to connect to the server, get streams, and process connections, the `ClientBackground` class extend `SwingWorker`. This allows for the GUI to function while the `SwingWorker` does things in the background and modifies the GUI as needed.

Similar to the Server class, the `ClientBackground` class contains functions `getStreams`, `processConnections`, `sendData`, and `closeConnections`. This class also contains methods such as `displayMessage` which adds a message to the GUI representing the message from another user and `connectToServer` which creates the client socket to make the connection to the server then displays the connection information.


**Database**

This database is hosted on a University of Iowa linux server. The database is connected within the constructors of each table’s respective class. Because the functionality of the actual queries is the same, it was better software design to make the classes part of an inherited set. The parent class contains all of the instance variables needed for the connection along with their getters and setters. This class, `MessageQueries`, also contains the methods for adding and selecting a user as well as add and selecting a message from the database. The child classes are `SWDMesssageQueries`, `Group9MessageQueries`, and `UserQueries`. The child classes specify the insert and select strings within their constructors by setting the `PreparedStatements`, and they set the connection.


**Extra Features**
* Check for certain strings when message is sent to replace with emoji unicode
* Allow users to signup and log in
* Provide GUI interface for clients
* Provide GUI interface for server
* Dynamic chat channels
* Ability to have multiple chats open simultaneously
* Chat window displays which user typed each message
* When connected to chat, window displays which chat the user is connected to
* When registering for ChatMeUp, if a username is already taken an error message appears letting the user know enter a different username


## User Documentation
To start the ChatMeUp program, the user must run the server first, followed by the client. When the server starts, it waits for a client connection. Once the connection is made, a log in window appears. If the user has not registered in the ChatMeUp program, they will have to create an account. To do this, the user enters in a username into the username field, and then a password into the password field. Once the Register button is clicked, the user now has their username and password saved and can log in with that information any time they open up ChatMeUp. If the username that they enter has already been take by another user, an error message will appear informing them to try a different username. When a new username is entered into the field, the user will click the Register button again to confirm creating an account. After the user has registered, the window will prompt them that the registration was successful and to click the Login button to sign into the chat. Before signing into the desired chat, the user indicates which chat they would like to enter. The options are “Software Design” and “Group Nine” and can be selected from the Select Chatroom dropdown box. When the user selects which chat they want to enter, the Login button causes a new chat window to appear on the screen. When this chat window opens, it will display all the previous messages that have already occurred in the chat. There will also be a message displayed in the chat window that will inform the user which chat they have entered. In the chat window, the text field at the top is where the user types the message. After they hit enter, the display will show the username immediately followed by the message. This is to show who is saying what within the chat. The user has the ability to use a certain selection of emoji within the text. Below is a list of the text the user could enter that would cause an emoji to appear. When the user wants to exit the chat, close the window normally. The Login window is still running, so the user can re-enter the same chat, or select a new chat to enter. To log back in, the user would select the chat desired, enter in their username and password and then click the Login button. Once the user has re-entered the chat, they are able to see all messages that have occurred in since the start of the program. This is true for if the user enters a different chat instead of re-entering the same chat. Using the Login window, the user can open up as many chats as they want. Each instance of the chat that is entered will appear in its own separate window. The user is able to close and open as many chats as they want as long as the Login in window continues to run.

**List of text phrases that cause an emoji to appear in chat window:**
* :) = smiling face
* :( = frowning face
* ;) = winking face
* B) = face with glasses
* poo = poop
* kitty = cat face
* This is due tomorrow = worried face
* finals = scared face
* <3 = heart

![diagram](https://class-git.engineering.uiowa.edu/swd2017/team09_swd/raw/master/Chatroom/doc/diagram.png)

## Java Docs
The java documents are served from a local web server on this machine. To start the web server, navigate to the directory immediately above where the source code is checked out (i.e. ~/git ) and then use "python -m SimpleHTTPServer" in that directory.

```
cd ~/git
python -m SimpleHTTPServer&
```

[Click Here to View JavaDocs](http://localhost:8000/team09_swd/blob/Chatroom/doc/index.html)

## Source Code
[Source Code](https://class-git.engineering.uiowa.edu/swd2017/team09_swd/tree/master/Chatroom/src)
