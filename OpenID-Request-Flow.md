Described below is the OpenID request flow required to successfully authenticate and log in to a chat room

### Log in to SE's OpenID

- Navigate to the openid login page <a href="https://openid.stackexchange.com/account/login" target="_blank">https://openid.stackexchange.com/account/login</a>
- Find the fkey value (hidden field)
- Log in using the fkey, username and password at <a href="https://openid.stackexchange.com/account/login/submit" target="_blank">https://openid.stackexchange.com/account/login/submit</a>
- Navigate to <a href="http://stackoverflow.com/users/login?returnurl=stackoverflow.com%2f" target="_blank">http://stackoverflow.com/users/login?returnurl=stackoverflow.com%2f</a>
- Log in using the fkey, username and password at <a href="http://stackoverflow.com/users/login?returnurl=stackoverflow.com%2f" target="_blank">http://stackoverflow.com/users/login?returnurl=stackoverflow.com%2f</a>
- Go to a room e.g. <a href="http://chat.stackoverflow.com/rooms/11/php" target="_blank">http://chat.stackoverflow.com/rooms/11/php</a> because it's the Most Unexceptional...
- Get the fkey (again, I'm fairly certain by now it stands for fuckingkey)
- Get the websocket URL by making a POST request to <a href="http://chat.stackoverflow.com/ws-auth" target="_blank">http://chat.stackoverflow.com/ws-auth</a> with the room id and the fkey

### Setup the websocket connection

- /ws-auth should return the websocket URI to connect to