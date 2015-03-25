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

# Server

**`join(channel)`**  
`channel`: channel name | `str`  
加入或創建一個 channel (room)  
  
**`leave(channel)`**  
`channel`: channel name | `str`  
離開 channel (room) ，如果本來就不在裡面會什麼都不發生
  
**`route_message(target_type, target, msg)`**  
`target_type`: "CHANNEL" or "USER" | `str`  
`target`: target name | `str`  
`msg`: 要傳送的訊息 | `str`  
將 `msg` 送給 `target`  
  
**`set_nick(new_nick)`**  
`new_nick`: new nickname | `str`  

# Client

**`init_conn(server_name, nick)`**  
`server_name`: the name of server (just like a nick) | `str`  
`nick`: your current nick | `str`  
  
**`get_message(fr_type, fr, msg)`**  
`fr_type`: "CHANNEL" or "USER" | `str`  
`fr`: the name of where msg from | `str`  
`msg`: 要傳送的訊息 | `str`  
從 `fr` 取得 `msg`  