# eider-smithy

**Describe an API in [Smithy](https://smithy.io), and get a client and a server for it in [Eider](https://github.com/eider-lang/eider-lang).**

[Clients and servers](docs/servers.md) · [Reference](docs/reference.md) · [Complete example](examples/notes) · [eider-aws](https://github.com/eider-lang/eider-aws) (the AWS SDK built on it)

> [!WARNING]
> **Alpha.** The API and the generated code change with Eider's minor versions. **A model without authentication traits gives a server
> that authenticates nobody.** Read [what to know about authentication](docs/servers.md#authentication) before you put a generated
> server on a network, and use TLS.

- **One model for both sides.** The client and the server come from the same file, so they agree on every name, type and error.
- **You write only the logic.** The generated server routes, decodes and encodes, and your type implements one method per operation.
- **Bad requests stop early.** Required members, lengths, ranges and patterns are checked before your method is called.
- **Authentication from the model.** For bearer tokens, API keys, basic passwords and SigV4, the server won't build without a verifier.
- **Changes show up at compile time.** Generate again after changing the model, and the compiler points to what your code has to follow.
- **Tested with Smithy's own cases.** Generated servers run Smithy's protocol tests, and the [results](docs/servers.md#smithys-protocol-tests)
  list the failures too.

## Get started

Build the generator, `smithy-gen`, once:

```sh
git clone https://github.com/eider-lang/eider-smithy.git
cd eider-smithy && sh scripts/build.sh && export SMITHY_GEN=$PWD/target/bin/smithy-gen
cd ..
```

Then make a package and add what the generated code uses:

```sh
eider new greet && cd greet
eider add smithy --git https://github.com/eider-lang/eider-smithy.git --version 0.12.0
eider add json --git https://github.com/eider-lang/eider-json.git --version 0.12.0
eider add http --git https://github.com/eider-lang/eider-http.git --version 0.12.0
```

This grants eider-smithy `clock` and `io`, and eider-http `clock`, `fs`, `io`, `net` and `threads`. eider-json needs nothing.

## Example

The model, `greet.smithy`:

```smithy
$version: "2"

namespace example.greet

@aws.protocols#restJson1
service Greeter {
    version: "2026-01-01"
    operations: [Greet]
}

@readonly
@http(method: "GET", uri: "/greet/{name}")
operation Greet {
    input := {
        @required
        @httpLabel
        @length(max: 20)
        name: String
    }
    output := {
        @required
        greeting: String
    }
}
```

Generate both sides:

```sh
$SMITHY_GEN server -o server.ei greet.smithy
$SMITHY_GEN client -o client.ei greet.smithy
```

The service, `main.ei`:

```rust
import std.io
import std.net
import std.service
import std.task
import http.server as listener
import greet.server

type Hello = { punctuation: String }

impl server.GreeterService for Hello {
    fn greet(self, input: server.GreetInput) -> Result[server.GreetOutput, server.GreetError] {
        let mut g = String.from("hello, ")
        g.append(input.name.copy())
        g.append(self.punctuation.copy())
        Ok(server.GreetOutput(g))
    }
}

fn main() uses net, io, clock, threads, fs {
    let srv = listener.listen(net.ipv4(127, 0, 0, 1, 8080), listener.config()).unwrap()
    let stop = task.root()
    // SIGTERM or Ctrl-C stops the server once the requests in flight are answered
    let signals = service.cancel_on_term(stop).unwrap()
    io.outln("listening on http://127.0.0.1:8080".bytes())
    let _stats = srv.serve(server.handler(Hello(String.from("!"))), stop).unwrap()
    let _signal = signals.join()
}
```

Run it with `eider run main.ei`, and call it from another terminal:

```text
$ curl http://127.0.0.1:8080/greet/sam
{"greeting":"hello, sam!"}
```

A name of more than 20 characters gets a 400 `ValidationException`. The generated client makes the same call from Eider, in `call.ei`:

```rust
import greet.client

fn main() uses net, io, clock, threads, fs {
    let c = client.new(String.from("http://127.0.0.1:8080")).unwrap()
    let out = client.greet(c, client.new_greet_input(String.from("sam"))).unwrap()
    print(out.greeting)    // hello, sam!
}
```

## What else is in the box

`smithy-gen` works with the `restJson1`, `awsJson1_0`, `awsJson1_1` and `rpcv2Cbor` protocols for servers and clients, and with more
for AWS clients. The package also has the parts by themselves:

| Module | For |
|---|---|
| `smithy.idl`, `smithy.model` | Reading Smithy models |
| `smithy.xml`, `smithy.cbor`, `smithy.eventstream` | XML, CBOR and AWS event streams |
| `smithy.rules` | The endpoint rules engine |
| `smithy.client`, `smithy.server`, `smithy.authn`, `smithy.sigv4` | What generated code runs on |

The [reference](docs/reference.md) lists them all, with the generator's commands.

## Limits

- Not generated yet: digest and custom authentication, event streams, streaming bodies, `@endpoint` host prefixes on
  the server, CBOR document values and the XML protocols. [The full list](docs/servers.md#not-generated-yet).
- A `@pattern` that Eider's regular expressions can't compile is not enforced.
- Servers don't limit failed login attempts. A captured SigV4 request can be replayed within 5 minutes either side of its date.
  [More to know](docs/servers.md#authentication).

## Development

```sh
sh scripts/build.sh     # fetch the dependencies, check every module, build smithy-gen
sh scripts/test.sh      # build, then the tests and smithy-gen's fixtures
```

[docs/development.md](docs/development.md) says what is tested, and how the output is compared with eider-aws.

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
Material from other projects, such as test data and code generated from their definitions,
stays under its own licence.
