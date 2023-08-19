
### `/password?addr=[SocketAddr]&name=[String]` `GET`
> request external authentication.
> This interface will first try to find the internal static certificate table, if not found, then request the external interface for authentication.

Response:

```rust
String
```

***

### `/events?kind=[kind]` `PUT`
> push event.
> Only subscribed events are pushed, other events are ignored.

Request:

```rs
enum Events<'a> {
    /// allocate request
    Allocated {
        addr: &'a SocketAddr,
        name: &'a str,
        port: u16,
    },
    /// binding request
    Binding { 
        addr: &'a SocketAddr 
    },
    /// channel binding request
    ChannelBind {
        addr: &'a SocketAddr,
        name: &'a str,
        number: u16,
    },
    /// create permission request
    CreatePermission {
        addr: &'a SocketAddr,
        name: &'a str,
        relay: &'a SocketAddr,
    },
    /// refresh request
    Refresh {
        addr: &'a SocketAddr,
        name: &'a str,
        time: u32,
    },
    /// node exit
    Abort { 
        addr: &'a SocketAddr, 
        name: &'a str 
    },
}
```
