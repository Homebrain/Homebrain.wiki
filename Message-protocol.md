Needs to be further discussed, but this is how it currently is

### Root structure

    {
        "id": string
        "type" : string
        "data" : string or dict
    }

ID should be something that represents either the node or the agent.
There is currently no decided way to represent it, just fill it with a descriptive name for now.

Type is the message type that tells what type of data the message contains.

What the datafield contains depends on the type, and here's a list of types

#### Button

typename: "button"

    {
        "action": "pressed", "released", "toggle"
    }

#### Lamp

typename: "lamp"

    {
        "action": "on", "off", "toggle"
    }

#### Text-to-Speech

typename: "tts"

    {
        "msg": string
        "language": (optional, defaults to english)
    }

#### Logging

Logging has two types, one for reading and one for writing.
Both have the same structure however.

Writing typename: "log"

Reading typename: "logmsg"

    {
        "level": "debug", "info", "warning", "error", "critical"
        "msg": string
    }