## Client Architecture Overview

This page describes the key components of the Java client implementation for the [Protocol Name] and how they interact.

```mermaid
---
config:
  theme: neo
---
flowchart LR
    A["Agent Subscriber"] --> B["Http Agent"]
    B --> C["Http Client"]
    C --> D["Remote Agent"]
    style D stroke-width:2px,stroke-dasharray: 2

```

## Component Descriptions

### Agent Subscriber
[Reference](https://github.com/Work-m8/ag-ui-4j/blob/main/packages/core/src/main/java/io/workm8/agui4j/core/agent/AgentSubscriber.java)

* Role: Acts as the entry point for receiving protocol events or messages
* Function: Subscribes to incoming data streams and forwards relevant information to the Agent

### Http Agent
[Reference](https://github.com/Work-m8/ag-ui-4j/blob/main/packages/http/src/main/java/io/workm8/agui4j/http/HttpAgent.java)

* Role: Core protocol handler responsible for managing HTTP interactions.
* Function: Encapsulates the logic for protocol-specific HTTP requests and responses.
* Details: Translates high-level protocol actions into HTTP calls that the Http Client executes.

## Http Client

[Reference](https://github.com/Work-m8/ag-ui-4j/blob/main/packages/http/src/main/java/io/workm8/agui4j/http/BaseHttpClient.java)

* Role: Low-level HTTP communication layer.
* Function Sends HTTP requests to the remote endpoint and handles responses.
* Details: Abstract networking details such as connection management and error handling.

Currently, the following Http Client implementations are available:

* [OkHttp](https://github.com/Work-m8/ag-ui-4j/blob/main/clients/ok-http)

