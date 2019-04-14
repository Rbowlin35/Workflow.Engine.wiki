Welcome to the Workflow.Engine wiki!

This is a personal project to develop a workflow engine to drive (or choreograph) microservices.  The heart of the system is the queues, however the engine itself should be queue agnostic so that any back-end queue system, such as MSMQ, RabbitMQ, Redis, SQL, etc. can be swapped out at the user's desire.  To start, it will implement queues in SQL as a simple first step to get the rest of the system working.

The engine will be stateless, storing the information for a job at the creation, so that if one instance of the engine goes down during the job's lifespan, another instance, or a rebooted instance, can pick the job back up and resume processing it.

The workflow is also component agnostic whereas a new component can be brought online and added to a workflow template

This is definitely a work in progress!

First challenge to conquer - how to initiate the workflow job.  At some point, the object creating the job request has to have access to an API, DB, queue, pub/sub or other mechanism that the workflow engine is monitoring in order to kick off the request.  In all cases, this seems to pose a single point of failure whereas if the API is down, the DB write doesn't work or the queue isn't available, then the request fails. For starters, the job creator will have direct access to the job engine's queues via the same mechanism that the other components will manage their own queues.
