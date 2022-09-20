external control api for nats message queue server.

## Public response

| values          | type            | tips                       |
|-----------------|-----------------|----------------------------|
| error           | Option\<String> | error info                 |
| data            | Option\<T>      | response data              |

## Auth - `turn.auth`

Request:

| values          | type           | tips                       |
|-----------------|----------------|----------------------------|
| addr            | SocketAddr     | udp client session address |
| realm           | String         | turn server realm          |
| username        | String         | session username           |

Response:

| values          | type           | tips                       |
|-----------------|----------------|----------------------------|
| password        | String         | session password           |

## Close - `turn.<realm>.close`

Request:

| values          | type           | tips                       |
|-----------------|----------------|----------------------------|
| username        | String         | session username           |

## Get state - `turn.<realm>.state`

Response:

| values          | type                             | tips                       |
|-----------------|----------------------------------|----------------------------|
| capacity        | u32                              | turn port capacity         |
| users           | Vec\<(String, Vec\<SocketAddr>)> | turn allocated user list   |
| len             | u32                              | users size                 |

## Get node - `turn.<realm>.node`

Request:

| values          | type           | tips                       |
|-----------------|----------------|----------------------------|
| username        | String         | session username           |

Response:

| values          | type       | tips                           |
|-----------------|------------|--------------------------------|
| channels        | Vec\<u32>  | turn allocated channel numbers |
| ports           | Vec\<u32>  | turn allocated port numbers    |
| timer           | u32        | allocated time                 |
| lifetime        | u32        | allocate lifetime              |

