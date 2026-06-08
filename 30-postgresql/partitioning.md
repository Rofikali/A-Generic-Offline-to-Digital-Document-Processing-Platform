# Partitioning Strategy

## Trigger Point

100M+ records

---

# Candidate Tables

audit_logs

events

documents

notifications

---

# Partition Type

Range Partitioning

By Month

Preferred

---

# Example

audit_logs_2026_01

audit_logs_2026_02

audit_logs_2026_03

---

# Benefits

Faster queries

Smaller indexes

Easier archival