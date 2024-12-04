## Project Title
Trivia Game

## Team
Cam Suess

## Project Objective
Develop a fully functional multiplayer trivia game using python and a third party trivia api. The game will allow many clients to connect at once and have the ability to choose to play solo, compete against random players, or invite friends to play a game together.

## Scope
* Inclusions: server.py file, client.py file, trivia api interfacing, player account creation, adding/removing friends, solo game creation, multiplayer game creation with random players, multiplay game creation with friends
* Exclusions: GUI (might add if time permits)

## Deliverables
* Fully functional server.py file
* Fully functional client.py file
* Completed SOW wiki page

## Timeline
* Sprint 0: 9/22/24 - Created GitHib repository for the project and included a README / SOW wiki page outlining the project details (1 Hour)
* Sprint 1: 10/6/24 - Implemented the core of the server.py and client.py files with basic functionality of sending a single question to connected clients and receiving their responses (3 hours)
* Sprint 2: 10/20/24 - Added a basic message class to be modified in the future for various gameplay functionality. Also reworked the client and server files to use the basic implementation and included notifications for when players enter/leave the server. Added a scoring mechanism.
* Sprint 3: 11/3/24 - Did a bunch of refactoring since last sprint:
* 1. Refactored message class to more closely follow the example in the lab and encode / decode messages in json objects. This implementation allows both the server and client to use the message class and the "action" can be set to determine the usage of the message.
* 2. Added a GameRoom class to server.py to allow players to create/join public/private game rooms. This will need to be worked on more but the basic functionality is there. Currently the public games function more closely to how I want private servers to function. I need to add the logic for players wanting to join public games to search through public games that exist and havent started yet. Once I have the creation of public/private servers working properly I can work more on the questions. In my previous build I had a semi-functional game flow working. Refactoring to allow for different game room types took priority this sprint after I decided to add it.
* Sprint 4: 11/17/24 - Work solely on fixing the issue with both clients not receiving the same question:
* 1. After extensive refactoring I've added multi threading on the client side to allow clients to both receive messages from the server and send messages to the server at the same time. I am still having issues with this. I think that my custom Message class is not handling data very well and buffered data is being lost leading to clients getting stuck in the game loop.
* 2. I plan on working on this more but may abandon the custom Message class if I am unable to figure it out. 
* 3. I have a lot of the functionality built out for Sprint 4 but until I figure out the data loss issue with my message passing I won't be able to test those features consistently. A lot of the methods are placeholders with simple logic that makes sense based on previous features that I can test such as the menu system and fetching/sending questions. 
* Sprint 5: 12/4/24 - Worked on removing custom Message class and finished error handling/testing
* 1. I decided to abandon my custom Message class since I was unable to figure out the data buffering issue and needed to focus on getting the gameplay to function correctly. Once I was able to move the json encoding/decoding into the client/server files themselves the data buffering was no longer and issue and I was able to flesh out the gameplay.
* 2. I implemented error handling for both the server and client allowing clients to connect/disconnect gracefully and notify affected players accordingly, notifies players when they try an invalid input, and helpful messages for the user.
* 3. I did rigorous testing of the game using different combinations of clients.
* 4. Security/Risk Evaluation:
- One security issue is that my messaging is not encrypted so messages that are passed from client to server could be read by an attacker. However, none of the messages would contain any sensitive information except if the user decided to use sensitive information as their username. Adding encryption or logic to not allow user to input certain things like a SSN as their username would help. I also don't have any mechanisms set up to help with DDOS attacks so the server could be overwhelmed if someone didn't want anyone else to play trivia for some reason. 

## Technical Requirements
* Hardware - Macbook Air
* Software - VSCode, Python, GitHub

## Assumptions
* We already have access to the necessary resources to make the game successful
* I will not need to pay for api access for trivia questions / answers

## Roles and Responsibilities
* Cam - lead developer, tester, project manager

## Communication Plan
N/A since I am working alone

## Additional Notes

