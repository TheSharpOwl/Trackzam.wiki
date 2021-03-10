Welcome to the Trackzam wiki!

## Architecture:

You can find the Miro Board for it [here](https://miro.com/app/board/o9J_lVv64Wk=/).

The Software Consists of 3 Parts:

1. ### Client Software:
   <img src="https://imgur.com/FtfCXVj.png" alt="client" width="400"/>
 
    * Written in C# .NET 5 and easy to use because it's asimple .exe and it has a user interface.
    * Supports automatic login (which stores the user logininfo in the registery of the current windows user).

2. ### Store Server
   <img src="https://imgur.com/aEPgUDq.png" alt="client" width="400"/>

3. ### Video Analyzing Server:
   <img src="https://imgur.com/1HcGfiE.png" alt="client" width="400"/>

    * Analyzes Videos which are sent by the Client.
    * Produces a list of states for the client video at specific time stamps in the output document without dependency on the source which consist of:
        <ol type = "a">
        <li>User is actively present</li>
        <li>User is looking away </li>
        <li>User is not present </li>
        <li>Voice detected </li>
        <li>Window focus changed </li>
        <li>One of sources is unavailable (Complete silence, Nothing on user video, etc) </li>
        </ol>

    * Produces a list of states for each source too:

     1. ### **Sound**

        * Usual background silence
        * Compelte silence
        * User is speaking
        * Background speaking
    
     2. ### **Keyboard**

        * Typing
        * System keys
        * Idle
    
     3. ### **User Video**
    
        * Looking at screen
        * Looking away
        * Not present
    
     4. **Opened windows**
        * %name of the active window%
