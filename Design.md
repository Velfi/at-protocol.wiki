## Codegen

```mermaid
flowchart LR
    lexdoc(Lexicon Doc) --> ir(Intermediate Representation)
    ir --> writer(Rust Code Writer)
```

[Lexicon spec](https://atproto.com/specs/lexicon)

## Sending a request

```mermaid
flowchart LR
    req(Input Struct) --> code(Generated Serializer) --> xrpc(XRPC Request)
```

## Receiving a response

```mermaid
flowchart LR
    xrpc(XRPC Request) --> code(Generated Deserializer) --> res(Output Struct)
```
