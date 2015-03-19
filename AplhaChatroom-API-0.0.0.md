# Model

User:
- nickname
- channels

Channel:
- users

# Communication

```json
{
    "type": "CALL",
    "funcname": "funcname",
    "params": "params"
}
```
`params` is a json string (list)

# Server

`join(channel)`  
加入或創建一個 channel (room)  
  
`leave()`  
離開當前的 channel (room)  
  
`send_message(target, msg)`  
`target`: ("CHANNEL" or "USER", name)  
`msg`: string  

# Client

`get_message(from, msg)`  
`from`: ("CHANNEL" or "USER", name)  
`msg`: string  
