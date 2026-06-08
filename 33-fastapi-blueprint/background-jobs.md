# Background Jobs

## Purpose

Handle long-running tasks.

---

# Candidates

OCR

Document Classification

Email

SMS

Exports

Analytics

---

# Architecture

API

↓

Queue

↓

Worker

↓

Result

---

# Queue Technologies

Phase 1

Redis + Celery

---

Phase 2

RabbitMQ

---

Phase 5

Kafka