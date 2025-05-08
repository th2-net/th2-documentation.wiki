# Overview
This document provides a structured overview of the core data organization concepts used in **Cradle**, a time-series data storage system designed for distributed environments. **Cradle** introduces logical abstractions — such as **Books**, **Pages**, **Scopes**, and **Session Groups** — to enable scalable, multi-tenant data management, efficient querying, and strict ordering of messages and events.

Each concept plays a critical role in how data is stored, accessed, and partitioned. This guide explains their purpose, relationships, and best practices for usage, including how to create and manage them using the th2-cradle-admin-tool.

Understanding these foundational components is essential for working effectively with th2-based systems and ensuring optimal performance and reliability of your data processing workflows.

## Book

A **Book** is a fundamental logical unit in **Cradle** used to organize, isolate, and manage stored data entities such as messages, events. It serves as a high-level container that groups related data based on logical separation criteria, such as:

* **Client-specific** data within a shared warehouse used for multi-client analytics
* **Sub-projects** under the same client, where each sub-project produces and consumes data independently
* **Software testing types**, such as functional testing (FT) and non-functional testing (NFT), which generate distinct sets of time-series data during test execution

**Cradle** has Apache Cassandra implementation, and the **Book** name is included as part of the composite [partition key](https://docs.datastax.com/en/cql-oss/3.3/cql/cql_using/useCompositePartitionKeyConcept.html) for all stored data. This design ensures efficient data distribution across the Cassandra cluster and enables high-performance queries scoped to a specific **Book**.

The use of **Books** supports multi-tenancy, simplifies data segmentation, and enables scalable management of time-series data in distributed environments.

**Book** can be created via the [th2-cradle-admin-tool](https://github.com/th2-net/th2-cradle-admin-tool) component using the following features:
* Call the **new-book** REST API method to create a new book (follow the book management link for more details).
* Configure **auto-book** and **auto-pages** features to create **Books** if they don't exist (follow the [th2 cradle admin tool configuration](https://github.com/th2-net/th2-cradle-admin-tool/blob/master/cradle-admin-tool-http/README.md#configuration) link for more details).

## Page

A **Page** is a logical subdivision within a **Book** that defines explicit data partitions based on timestamps. When data is written, it is assigned to a specific **Page** determined by the timestamp of the data entity.

**Pages** typically should be created when a new activity begins — such as a BigButton run or a load test. New **Page** creation can also be scheduled (e.g., created daily) or pre-defined to align with future data partitioning needs.

**Cradle** enforces a constraint where **Pages** cannot be created, modified, or deleted if the time difference between the current moment and the **Page's** start time is less than two minutes (by default). This safeguard prevents race conditions and ensures temporal consistency.

**Pages** can be created via the [th2-cradle-admin-tool](https://github.com/th2-net/th2-cradle-admin-tool) using two methods:
* **API**: Call the new-page REST API method (see page management documentation for details).
* **Configuration**: Enable auto-pages to create **Pages** automatically at fixed intervals (see admin tool configuration for more information).


**Note**: When dealing with high data volumes — such as during load testing — it is important to ensure that **Pages** are rotated frequently enough to prevent excessive data accumulation. Avoid allowing a **Page** to grow beyond recommended limits of [100 Mb](https://docs.datastax.com/en/planning/oss/data-model.html#large-partitions), as large partitions can trigger warnings in Cassandra logs and degrade performance. Administrators are responsible for defining or adjusting **Page** creation logic accordingly.

Data retrieval can be performed either by **Page ID** or by time range, with **Cradle** seamlessly reading from multiple adjacent **Pages** when necessary.

## Scope

A **Scope** segments event data within a **Book** and **Page**. It enables the partitioning of independent event streams, allowing for more organized and isolated data handling in th2 storage.

**Events** within a single **Scope** can reference one another, but cross-scope references are not allowed. This design ensures logical encapsulation of event sequences.

Most th2 components (e.g., **act**, **codec**, **check1**) use **Scopes** to publish events relevant to their operations. For example:
* **Events** related to a specific gRPC request will be grouped under the same **Scope**.
* The **Parent Event ID** field in message handling uses **Scopes** to track hierarchical event relationships.

**Scopes** can be used to logically group events by context. Common examples include:
* **Component-based**: A component may produce events under a **Scope** named after itself, especially for system-level logs (e.g., root events, initialization errors).
* **Initiator-based**: Users may define **Scopes** based on test initiators or owners to isolate test runs or execution segments.

## Session Group / Alias / Direction

These attributes define the structure and flow of message streams in th2:
* **Direction**: Indicates the logical flow of messages, such as incoming (**FIRST**) or outgoing (**SECOND**). Each direction defines a strictly ordered stream.
* **Session Alias**: A unique identifier for a message stream within a **Book**. Every component that produces messages must use a distinct **Session Alias**. Conflicts arise if:
  * Multiple components publish messages to the same **Session Alias** in the same **Book** concurrently.
  * **Message** timestamps or sequence numbers are non-monotonic.

  Such conflicts will prevent message storage by th2-mstore.

* **Session Group**: Segments message streams further within a **Book** and **Page**. This attribute is used to isolate logically independent streams and optimize processing, especially when numerous **Session Aliases** are used. It’s particularly important in dynamic environments like REST APIs, where new aliases may be created frequently.

## th2 data entities identifiers

Each data entity in th2 is uniquely identified using a combination of a **Book** and **timestamp** (used to resolve the corresponding **Page**), along with other relevant attributes. The formats are:
* **Message**:
  ```text
  <book>:<session alias>:<direction>:<timestamp>:<sequence>
  Example: test_book:fix_client:1:20210629121524000000000:1624605029087041327
  ```
* **Event**:
  ```text
  <book>:<scope>:<timestamp>:<id>
  Example: test_book:mstore:20210629121524000000000:0ce6f568-baac-4ff3-810d-9300187a80bb
  ```

These identifiers ensure efficient storage and retrieval of time-series data across distributed environments.
