# Classes

## Agent

Agents are essentially [Actors](https://en.wikipedia.org/wiki/Actor_model) (an easy to understand implementation of actors can be found [here](https://www.pykka.org/en/latest/)). It's always a thread, managed by AgentManager and can communicate with other Agents via the Dispatcher.

## Dispatcher

Handles all messages between Agents. Makes sure messages get to their proper destination(s) and nowhere else.

## AgentManager

Starts, stops and keeps a record of agents.

TODO: Explain it's responsibilities in better detail.


# Module/Addon System

TODO: How does the globals in packages `__init__.py` files work?