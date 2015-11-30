# Classes

## Agent

Agents are essentially [Actors](https://en.wikipedia.org/wiki/Actor_model) (an easy to understand implementation of actors can be found [here](https://www.pykka.org/en/latest/)). It's always a thread, managed by AgentManager and can communicate with other Agents via the Dispatcher.

## Dispatcher

Handles all messages between Agents. Makes sure messages get to their proper destination(s) and nowhere else.

### The event chain

The event chain is actually a super simple concept. The big picture is that Agents are written without directly referencing their "upstream event flow" dependencies. That is, if we consider the chain ButtonListener -> Chunker(5) -> LaunchNukes, each component does not in principle depend on its predecessors in the event flow (although it might actually need to depend on them informally if it needs to understand some specific data).  The only connection between the agents is that the downstream agents need to listen to the output event names of their preceding agents.

So, assuming all of that - what API would you actually use to construct an interesting chain like the one mentioned above? The most basic way to do this is simply to do the following:

- Make ButtonListener output "a" events.
- Make the Chunker listen to "a" events and output "b" events
- Make LaunchNukes listen to "b" events

The only problem with this is that it's very tedious to set up. Each event name needs to be written once for each component that is involved, and the usage is fragile when changed (it's easy to forget to change one of the constructor parameters and have the system fail silently). So, to achieve the same functionality in a more fragile way, we use the dispatcher.chain() method. Essentially, we just encode the semantics of the event flow implicitly, by the order of arguments to chain().

So, we now do as follows:

dispatcher.chain("button", Chunker(5), LaunchNukes("Imaginationland"))

This generates some suitable event names and ensures that the output type of Chunker matches the type that LaunchNukes listens to, etc. The main problem with this is that expressing branching event chains/trees is very cumbersome. We discussed some alternative APIs for cleanly expressing a tree-like event flow, but didn't decide on any best option.

I'm not opposed to completely reworking the event architecture (or anything else you're interested in trying!). The reason we went with the current architecture is just that it was super simple, but still capable of handling any situation that we could come up with during the week of the competition.

* Also, the reason chain() takes a first argument that is a String is that in all the cases we were testing there was some external Listener thread that ran independently of any chain, outputting hardcoded event names. Ideally though it shouldn't be any different from the other agents.

## AgentManager

Starts, stops and keeps a record of agents.

TODO: Explain it's responsibilities in better detail.


# Module/Addon System

The module system is very simple at its current state. When homebrain starts, it looks for python modules in the agents folder. The \_\_init\_\_.py file is supposed to include two things.

Firstly, it should import the file of the agent class so it can start it knows where it is.

Secondly, it should define the agentclass and autostart variables. The agentclass variable should simply point to the class, and the autostart variable should be a bool that states if it should be started at startup or not. Technically, if you do not want to autostart the agent you do not have to define these variables, but I hope that you guys know the second rule in zen of python: "Explicit is better than implicit."