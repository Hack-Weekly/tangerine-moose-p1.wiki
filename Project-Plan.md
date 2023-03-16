The Tangerine Moose Chatroom is a Real-time Chat Application that will allow users to chat with one another.

## Requirements
- Users are allowed to join a chat room after submitting a nickname. Nicknames must be unique in a chatroom.
- While being in a chatroom, a user may send and receive to and from other users. 
- Messages must appear in real-time, which means that the client must not need to make API calls at regular intervals to the server. (polling)

## Bonus features
Add authentication to the application. This will allow users to:
* Reserve their nickname, so other users cannot pick the same username/nickname.
* Add new friends and view their friends' online status.
* Create a private chatroom (limited to one per user during their session) and invite other registered users.
* Send and receive direct messages to and from other registered users.
* Admins (users with special privileges) are allow to kick and ban other users. Admins' nickname will also contain [Admin] tag.
* Upload profile picture

## Milestones
**Week 1:**
- Set up the front-end and back-end of the application
- Home screen with the login UI (without authentication), and the chatroom UI in the front-end
- Integrating Socket.IO into the web application. Socket.IO is composed of two parts:
  * A server that integrates with (or mounts on) the Node.JS HTTP Server [socket.io](https://github.com/socketio/socket.io)
  * A client library that loads on the browser side [socket.io-client](https://github.com/socketio/socket.io-client)