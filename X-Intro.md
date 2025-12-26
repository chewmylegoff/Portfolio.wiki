# X Intro

The X is a programming language, specifically designed for developing applications using the X framework. X framework provides efficient, reliable, scallable, and distributed execution of user applications on the basis of [actor model](https://en.wikipedia.org/wiki/Actor_model).

## X & multitasking

X [actors](https://github.com/chewmylegoff/Portfolio/wiki/Modules/Actor/Language_Actor.html#language-actor) act as subjects responsible for computation of tasks in a cooperative multitasking mode (see [green threads](https://en.wikipedia.org/wiki/Green_thread)).

## X & reactive programming

X allows you to implement reactive programming. Actors are reactive by default: no event, no execution — no load on CPU. Once actor execution is triggered by incoming [message](https://github.com/chewmylegoff/Portfolio/wiki/Modules/Language_message.html#language-message), the actor can execute long-running tasks, while, at the same time, being responsive to other events. This allows for effective utilization of multi-CPU architectures, resulting in high performance and efficiency.

## X & reliability

X allows for Reactor framework to be reliable in terms of deterministic, fail-safe execution: even if unexpected shutdown or storage system issues occur, information is recovered safely. User-level code of applications do not require any special actions to support the cooperative execution and ensure reliability of Reactor framework.

## X & distributed execution

X allows to implement distributed execution of applications. Applications can run in multi-server, multi-process environment, the network communication between actors is built-in. Actors are grouped into nodes while each node provides equal performance. An application can run efficiently even on one node. The user application code doesn’t need to know, and isn’t dependent on, which node it’s running on.

## X & scalability

By incrementing the amount of nodes or by modifying existing node configurations, one may scale the overall application performance transparently to the user code.

This documentation provides a comprehensive reference for RPL, its runtime environment, and code generation. Reading the X reference assumes that the reader has a basic understanding of the main X concepts.