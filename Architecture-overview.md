The system in making is a job processor which takes jobs that need to be executed as an input and generates job result logs as its output.

On the highest level the system looks like this:

```mermaid
graph LR
    A((Job Source)) -- jobs --> B[Job Processor]
    B -- execution results --> C[Output Logs]
```

To make the job processor capable of processing a large amount of jobs, it was decided that it would consist of two types of nodes:
* Distributed Task Scheduler node (DTS)
* Worker node

The worker node will be the one actually executing the incoming job. We want to have multiple worker nodes so that if there are many jobs, we can execute them on different nodes. The DTS node will act as a load balancer that will track the usage and healthiness of all worker nodes and use different algorithms to decide which job should go on which worker node.

With this information we can dive a little deeper into the contents of the Job Processor through the following diagram:

```mermaid
flowchart LR
    subgraph JobProcessor
        direction LR
        subgraph Workers
          direction TB
          C[Worker]
          D[Worker]
          E[Worker]
        end
        B{DTS} -- job delegation --> Workers
        Workers -- usage info, health --> B
    end

    A((Job Sources)) -- jobs --> JobProcessor
    JobProcessor -- job results --> F[Output Logs]
```

The technology used for implementation of DTS and worker nodes is Golang. For communication between DTS and worker nodes gRPC will be used.