## Controller

### `/stats` `GET`
> get server status.

Response:

```rust
Stats {
    /// Software information, usually a name and version string.
    software: String,
    /// The listening address of the turn server.
    bind_address: SocketAddr,
    /// The external address of the turn server.
    external_address: SocketAddr,
    /// The running time of the server, in seconds.
    uptime: u64,
    /// Turn server port pool capacity.
    port_capacity: u16,
    /// The number of ports that the turn server has classified.
    port_allocated: u16,
    /// The partition where the turn server resides.
    realm: String,
}
```

### `/workers` `GET`
> Get a list of workers.
> Workers are bound to the internal threads of the server. Through this interface, you can get how many threads currently exist in the server, and how much data processing capacity each thread has.

Response:

```rust
Vec<Worker {
    /// The total number of data packets that the turn server has received so
    /// far.
    receive_packets: u64,
    /// The total number of packets sent by the turn server so far.
    send_packets: u64,
    /// The total number of packets that the turn server failed to process.
    failed_packets: u64,
}>
```

### `/users?skip=[number]&limit=[number]` `GET`
> get user list.
> This interface returns the username and a list of addresses used by this user.

Response:

```rust
HashMap<String, Vec<SocketAddr>>
```

### `/node?addr=[SocketAddr]` `GET`
> Get node information.
> This interface can obtain the node basic information and assigned information, including the survival time.

Response:

```rust
INode {
    /// Username for the current session.
    username: String,
    /// The user key for the current session.
    password: String,
    /// The lifetime of the current user.
    lifetime: u64,
    /// The active time of the current user, in seconds.
    timer: u64,
    /// List of assigned channel numbers.
    allocated_channels: Vec<u16>,
    /// List of assigned port numbers.
    allocated_ports: Vec<u16>,
}
```

### `/node?addr=[SocketAddr]` `DELETE`
> Delete a node under the user.
> This will cause all information of the current node to be deleted, including the binding relationship, and at the same time terminate the session of the current node and stop forwarding data.

Response:

```rust
bool
```

## Hooks

### `/auth?addr=[SocketAddr]&name=[String]` `GET`
> request external authentication.
> This interface will first try to find the internal static certificate table, if not found, then request the external interface for authentication.

Response:

```rust
String
```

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
