
---

- [ ] **Contracts** {define RequestVote, AppendEntries, InstallSnapshot, and ClientCommand structs} ⏳ 2026-12-30
- [ ] **Simulated network** {build an in-memory router first so tests can drop, delay, and partition packets deterministically} ⏳ 2026-12-31 
- [ ] **Leader election** {add randomized election timeouts, term updates, majority voting, and leader heartbeats} ⏳ 2027-01-01 
- [ ] **Log replication** {leader appends commands, syncs followers, rolls back mismatched logs, advances commitIndex on majority} ⏳ 2027-01-02 
- [ ] **Crash persistence** {write term, vote, and log to WAL with fsync before answering RPCs; replay WAL on boot} ⏳ 2027-01-03 
- [ ] **KV state machine** {run an apply loop that reads committed entries, mutates the KV store, and wakes waiting client calls} ⏳ 2027-01-04 
- [ ] **Client safety** {redirect followers to the leader, attach client ID + sequence number, skip duplicate commands} ⏳ 2027-01-05 
- [ ] **Log compaction** {snapshot KV state + last included index/term, truncate old WAL, stream InstallSnapshot to lagging nodes} ⏳ 2027-01-06 
- [ ] **Real networking & CLI** {swap in TCP/HTTP transport and add a simple CLI client for Get/Put/Delete} ⏳ 2027-01-07 
- [ ] **Chaos tests & proof** {kill leaders mid-write, heal split-brains, measure throughput/p99 latency, write a crisp README on bugs and trade-offs}⏳ 2027-01-01  