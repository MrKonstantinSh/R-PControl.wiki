### Introduction
The application consists of two parts:
* Server part (_RPC-Server.exe_) - runs on the PC that you want to control.
* Client part (_RPC-Client.exe_) - runs on your PC, with which you will control the other PC.

### Server part
1. Run _RPC-Server.exe_ on the PC you want to control.
2. After launching, an application window will appear on your screen.
3. Click the "Start sharing" button.
4. A dialog window will appear in which you need to select a location to save the file with invitation (_.xml_ file).
5. If everything went well, you will see a message in the "Log" field about the successful start of the session and waiting for the client to connect.

_*Note:_ you need to deliver the invitation file by any means to the computer from which you will control the computer on which the server part of the application is running.

### Client part
1. Run _RPC-Client.exe_ on the computer from which you want to control another computer.
2. After launching, an application window will appear on your screen.
3. Click the "Connect" button.
4. A dialog window will appear in which you need to select a file with invitation (.xml file).
5. If everything goes well, then you will connect to another PC.

_*Note:_ in the "Access level" drop-down list, you can select the access level:
* DO NOT SHOW - the remote control session remains, but you cannot see the screen.
* VIEW SCREEN - you can see what is happening on the PC screen, but you can not control it.
* PC CONTROL - you can control PC.
