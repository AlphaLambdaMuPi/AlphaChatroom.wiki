# Model

User:
- nickname
- channels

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

## error message
```
{
  "type": "ERROR",
  "msg": error_message
}
```

# Server

`join(channel)`  
`channel`: channel name | `str`  
加入或創建一個 channel (room)  
  
`leave(channel)`  
`channel`: channel name | `str`  
離開 channel (room) ，如果本來就不在裡面會什麼都不發生
  
`route_message(target, msg)`  
`target_type`: "CHANNEL" or "USER" | `str`  
`target`: target name | `str`  
`msg`: 要傳送的訊息 | `str`  
將 `msg` 送給 `target`  
  
`set_nick(new_nick)`
`new_nick`: new nickname | `str`

# Client

`get_message(from, msg)`  
`from`: ("CHANNEL" or "USER", name)  
`msg`: string  
