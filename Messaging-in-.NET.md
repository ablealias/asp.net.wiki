# Messaging in .Net

**Message Queues** - The asynchronous communication which decouples the components of an application.

**Messaging Patterns** - **_Fire-and-Forget, Request-Response, Publish-Subscribe_**

**Fire-and-Forget**
---------------------
1. The client sends messages to a queue 
2. Queue confirms receipt
3. Messaging Handler retrieves the message
4. Processes the work 
5. Handler confirms message completely.

**Request-Response**
-----------------
1. Client sends a message + reply address
2. Messaging Handler retrieves the message
3. Handler processes the work
4. Send a completion response message to the response queue
5. Client retrieves response message

**Publish-Subscribe**
----------------------------
1. Subscribers register with queue
2. Publisher sends a message to the queue
3. The queue confirms the receipt
4. Queue forwards message to all subscribers 
