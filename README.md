# Event-Driven Architecture with Redis Streams - Juan Esteban Rodriguez

## Overview

This laboratory demonstrates how to build an **Event-Driven Architecture (EDA)** using **Redis Streams** as the messaging infrastructure.

Instead of tightly coupling services through synchronous API calls, producers publish business events to a stream, while multiple consumer groups process those events independently. This approach improves scalability, fault tolerance, and service decoupling.

Redis Streams provides several enterprise-level messaging features including:

- Persistent event storage
- Consumer Groups
- Message acknowledgements (ACK)
- Pending message recovery
- Event replay
- Independent consumers

---

# Learning Objectives

After completing this lab you will be able to:

- Understand the principles of Event-Driven Architecture.
- Publish business events using Redis Streams.
- Create and manage Consumer Groups.
- Consume events independently from multiple services.
- Acknowledge processed events.
- Inspect pending messages.
- Recover unacknowledged events.
- Simulate consumer failures.
- Compare Redis Pub/Sub with Redis Streams.

---

# System Architecture

```

Client Request
│
▼
Producer Service
│
▼
Redis Stream
(banco.transferencias)
│
├──────────────► Fraud Service
│
├──────────────► Notification Service
│
└──────────────► Audit Service

```

---

# Technologies

- Redis 7
- Redis Streams
- Docker
- Redis CLI

---

# Event Structure

Each transfer is represented as a business event.

Example:

```json
{
  "eventId": "evt-1001",
  "transferId": "tr-987",
  "from": "cta-101",
  "to": "cta-202",
  "amount": "150000",
  "currency": "COP",
  "createdAt": "2026-06-23T10:15:00"
}
```

### Event Design Guidelines

- Event names should describe something that already happened.
- Every event must contain a unique identifier.
- Include all information required by consumers.
- Store timestamps for auditing purposes.

---

# Laboratory Guide

## Step 1 — Start Redis

Launch a Redis container.

```bash
docker run --name redis-eda -p 6379:6379 -d redis:7
```

Verify that the container is running.

```bash
docker ps
```

Open the Redis CLI.

```bash
docker exec -it redis-eda redis-cli
```

![rediscontainer.png](docs%2Frediscontainer.png)
---

## Step 2 — Create Consumer Groups

Create the first consumer group.

```bash
XGROUP CREATE banco.transferencias fraude-group $ MKSTREAM
```

Create the notification group.

```bash
XGROUP CREATE banco.transferencias notif-group $
```
![groups.png](docs%2Fgroups.png)

---

## Step 3 — Publish an Event

Insert a new event into the stream.

```bash
XADD banco.transferencias * \
eventType TransferenciaCreada \
eventId evt-1001 \
transferId tr-987 \
amount 150000 \
currency COP
```

Redis automatically assigns a unique Stream ID.

Display all stored events.

```bash
XRANGE banco.transferencias - +
```
![firstevent.png](docs%2Ffirstevent.png)

---

## Step 4 — Consume the Event (Fraud Group)

Read the event as the first fraud consumer.

```bash
XREADGROUP GROUP fraude-group consumidor-1 COUNT 1 BLOCK 5000 STREAMS banco.transferencias >
```

Verify pending messages.

```bash
XPENDING banco.transferencias fraude-group - + 10
```

Expected result:

- The event is processed.
- No pending messages remain.

![consumer.png](docs%2Fconsumer.png)
---

## Step 5 — Consume from the Notification Group

Read exactly the same event using another consumer group.

```bash
XREADGROUP GROUP notif-group consumidor-notif COUNT 1 BLOCK 5000 STREAMS banco.transferencias >
```

Acknowledge the message.

```bash
XACK banco.transferencias notif-group 1784050105981-0
```

Notice that both consumer groups process the same event independently.

![NotificationConsumer.png](docs%2FNotificationConsumer.png)
---

# Redis Streams Advantages

| Feature | Redis Pub/Sub | Redis Streams |
|----------|---------------|---------------|
| Persistent Messages | ❌ | ✅ |
| Consumer Groups | ❌ | ✅ |
| ACK Support | ❌ | ✅ |
| Replay Messages | ❌ | ✅ |
| Pending Queue | ❌ | ✅ |
| Reliable Delivery | ❌ | ✅ |

Redis Streams is therefore a better choice for business workflows where reliability is required.

---

# Best Practices

- Use past-tense event names.
- Keep events immutable.
- Generate unique event identifiers.
- Design consumers to be idempotent.
- Separate business responsibilities into different Consumer Groups.
- Monitor pending messages.
- Configure retry policies.
- Use Dead Letter Streams for unrecoverable failures.

---

# Conclusion

Redis Streams provides a lightweight yet powerful event broker capable of supporting modern Event-Driven Architectures.

Throughout this laboratory, multiple independent consumer groups processed the same business event without direct communication between services. The ACK mechanism guaranteed reliable processing, while pending messages demonstrated how Redis supports fault recovery and message redelivery.

These capabilities make Redis Streams an excellent solution for distributed systems requiring scalability, reliability, and loose coupling.
