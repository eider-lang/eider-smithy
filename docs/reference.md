# eider-smithy reference

The modules and the code generator. [servers.md](servers.md) is the guide to generated clients and servers, and the
[README](../README.md) is the short introduction.

## Modules

| Module | What |
|---|---|
| `smithy.idl` | the Smithy IDL (2.0 and 2.1) read into Smithy's JSON AST |
| `smithy.model` | a model from JSON AST documents or `.smithy` files: shapes, traits, mixins, `apply`, elided members, flattening |
| `smithy.prelude` | Smithy's prelude (`smithy.api`) |
| `smithy.client` | the types generated clients use (`Request`, `Response`, `Error`, `Protocol`) and reading each protocol's errors |
| `smithy.rules` | the endpoint rules engine, with the standard library and the AWS rules functions |
| `smithy.xml` | an XML reader and writer (DOCTYPEs refused) |
| `smithy.cbor` | CBOR (RFC 8949) reader and writer, for rpcv2Cbor |
| `smithy.eventstream` | AWS event stream framing (`application/vnd.amazon.eventstream`), with its checksums |
| `smithy.server` | the runtime generated servers use |
| `smithy.compress` | `@requestCompression` for generated clients of non-AWS services |
| `smithy.authn`, `smithy.sigv4` | authentication for generated servers and clients |
| `smithy.codec` | the encodings the protocols share: timestamps, numbers, blobs, JSON members, query forms, REST labels and headers |

## smithy-gen

`tools/smithy-gen/` is the code generator, an Eider program (a package of its own,
`smithy_gen`; `sh scripts/build.sh` builds it as `target/bin/smithy-gen`). It reads models with
`smithy.model` (JSON AST, or `.smithy` files through `smithy.idl`) and writes one Eider client
module per service: a type per structure and union with its constructor, the protocol's
serializers and deserializers (awsJson1_0, awsJson1_1, awsQuery, ec2Query (clients), restJson1, restXml (clients), rpcv2Cbor), a function
per operation, `<op>_pages` for paginated operations and `wait_<name>` for waiters.

```sh
target/bin/smithy-gen aws <api-models-aws checkout> [-o dir] [service ...]
target/bin/smithy-gen aws-protocol-tests <smithy checkout | their JSON AST> [-o dir] [--tests dir] [module ...]
target/bin/smithy-gen model --module <name> [--dir <models dir>] [--service <shape id>] \
    [--header <file>] [-o out.ei] <file.json|file.smithy> ...
```

`aws` writes eider-aws's 13 service modules (`sts.ei`, `dynamodb.ei`, ..., or the model
directories named) to `dir`; `aws-protocol-tests` writes eider-aws's clients for Smithy's AWS
protocol test services (`tests/protocol/json10.ei`, ...) and, with `--tests`, their test
programs (`protocol_json10_test.ei` and `.out`: every client request and response case of
`smithy.test`, `suite.ei`); `model` writes the module for one
service of the given files. A model with `.smithy` files is read as `scripts/smithy-ast.ei
--flatten` writes it (shapes and object keys sorted), the JSON AST other tools see.
`gen.ei` is the protocol-independent core; `aws.ei` is the AWS layer: the module's header and
imports (`aws.client` as the SigV4 runtime, `aws.partitions`), `Client` and `new`, the
protocol and signing name from the `aws.*` traits, S3's bucket in the host, and the endpoint
rule set as `RULES`. A generator for other Smithy services is another such layer over the
same core (`gen.Options`: the protocol, the call that sends a request, whether AWS's traits
count).
