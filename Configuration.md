* `--bind <BIND>`  

```text
the address and port bound by UDP Server. currently, it does not support binding
multiple addresses at the same time. the bound address supports ipv4 and ipv6.

[env: TURN_BIND=]  
[default: 127.0.0.1:3478]  
```

* `--cert-file <CERT_FILE>`

```text
The internal format of the file is TOML, and the content is `[username]="[password]"`.
This option can be used to specify the static identity authentication information used
by the turn server for verification. Note: this is a high-priority authentication
method, turn The server will try to use static authentication first, and then use
external control service authentication.

[env: TURN_CERT_FILE=]
```

* `--controller-bind <CONTROLLER_BIND>`

```text
This option specifies the http server binding address used to control the turn server.

Warn: This http server does not contain any means of authentication, and sensitive
information and dangerous operations can be obtained through this service, please do not
expose it directly to an unsafe environment.

[env: TURN_CONTROLLER_BIND=]  
[default: 127.0.0.1:3000]
```

* `--ext-controller-bind <EXT_CONTROLLER_BIND>`

```text
This option is used to specify the http address of the external control service.

Warn: This http server does not contain any means of authentication, and sensitive
information and dangerous operations can be obtained through this service, please do not
expose it directly to an unsafe environment.

[env: TURN_EXT_CONTROLLER_BIND=]  
[default: http://127.0.0.1:3000]
```

* `--external <EXTERNAL>`

```text
specify the node external address and port. for the case of exposing the service to the
outside, you need to manually specify the server external IP address and service
listening port.

[env: TURN_EXTERNAL=]  
[default: 127.0.0.1:3478]
```

* `-h, --help`

```text
Print help information
```

* `--realm <REALM>`

```text
specify the domain where the server is located. for a single node, this configuration is
fixed, but each node can be configured as a different domain. this is a good idea to
divide the nodes by namespace.

[env: TURN_REALM=]  
[default: localhost]
```

* `--threads <THREADS>`

```text
by default, the thread pool is used to process UDP packets. because UDP uses SysCall to
ensure concurrency security, using multiple threads may not bring a very significant
performance improvement, but setting the number of CPU cores can process data to the
greatest extent package.

[env: TURN_THREADS=]
```

* `-V, --version`

```text
Print version information
```