# Model

User:
- nickname
- own_channels

Channel:
- users

# Communication

## function call
```
{
  "type": "CALL",
  "func": func_name,
  "params": params
}
```
`params` is a list

## error message
```
{
  "type": "ERROR",
  "msg": error_message
}
```

# Server

**`join(channel)`**  
`channel`|`str`: channel name  
加入或創建一個 channel (room)  
  
**`leave(channel)`**  
`channel`|`str`: channel name  
離開 channel (room) ，如果本來就不在裡面會什麼都不發生
  
**`route_message(target_type, target, msg)`**  
`target_type`|`str`: "CHANNEL" or "USER"  
`target`|`str`: target name  
`msg`|`str`: 要傳送的訊息  
將 `msg` 送給 `target`  
  
**`set_nick(new_nick)`**  
`new_nick`|`str`: new nickname  

**`set_avatar(base64pic)`**  
`base64pic`|`base64str`: A base64 string representation of the user's avatar  

**`request_channels()`**  
Get the channel the user is currently on  

**`request_users_in_channel(ch)`**  
`ch`|`str`: The channel client requested  

# Client

**`init_conn(server_name, nick)`**  
`server_name`|`str`: the name of server (just like a nick)  
`nick`|`str`: your current nick  
  
**`get_message(msg, fr, channel)`**  
`msg`|`str`: 傳送過來的訊息  
`fr`|`str`: the name of where msg from  
`channel`|`str`: the name of channel that the message belongs to (will be `null` if this is a direct message)  
從 `fr` 取得 `msg`  

**`get_channels(list)`**
Reply from `request_channels`

**`get_users_in_channel(ch, list)`**
Reply from `request_users_in_channel`

# To Do
## Server
**`request_sending_file_token(channel)`**
Request a token to send a file

**`get_file(token, base64f)`**
Server get the file. `base64f` will be a string of length
not exceeding `1024` chars

## Client
**`get_sending_file_token(token)`**
Receive from `request_sending_file_token`