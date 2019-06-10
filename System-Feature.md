
    
The clients have three fundamental requirements. They are Logging into the webapp, broadcast and sending private messages. It is going to be explained below how the requirements met and how the features improve the system.

Logging into the system:
The system can authenticate the identity of the user by sending the api/ping to the login server and getting the information of verification. If the password matches the username, the login server will response the client webapp with a {‘basic’}.  When the client webapp receive the correct response, a new key pair will be generated and used for future message encryption and decryption. Meanwhile, the public key in the key pair will be upload to login server via api/add_pubkey. In addition, the webapp is going to report the user’s status every two minutes. A thread was applied here for the report. The user can choose their status on the Home page. For privacy reason, even if the user logs into the webapp, the online will not be reported until the user selects it. This design allows the user to use some functions even when he is in offline status and avoid some disturbance from friends.


Broadcast:
When the user gets into the Home page, the Broadcast option is displayed in the center module. Clicking it and the user will be guided to Broadcast page. The all the broadcasts, timestamp of broadcast and broadcaster are stored inside the local database. All these information are going to be loaded and displayed when page forming. Meanwhile, the information of all the clients will be updated here for the later operation. The broadcasts will be displayed by order of their timestamp. When the user wants to send a broadcast from webapp, the broadcast will be saved to the local database and then send to every online user. Then, the page will refresh.


Private message:
The private message page has a user list on the left side which displayed all the information from user list which is updated when jumping into this page. They are ranged by capital of their username. User can open the chat window on the right side by clicking the username of the person he wants to talk to. It is the same as broadcast; the chat history stored in the database will be loaded when the user opens chat window. The message will be store in the local database before it is sent to the target user. The payload of privatemessage will be saved as well. If the target user can use api/checkmessage to send the request to the user to get the message he didn’t receive in offline time.
The page will refresh after the message is sent. The button at the up-right corner allows user go to Home page or broadcast. 