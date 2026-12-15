# Concurrent HTTP server in C

I built a small HTTP server in C to learn what changes when more than one client can access the same resource. A worker pool processes requests concurrently. In separate synchronization work, I implemented a bounded queue using mutexes and condition variables, and a reader-writer lock. The design question was how to keep workers moving without letting overlapping operations on a file interfere with each other.

## What I can demonstrate

During a later portfolio audit, the recovered queue completed 10,000 FIFO handoffs in each of three local runs. A separate test checked reader-writer exclusion and exact write counts in all three lock modes. These checks were on the synchronization modules, not an end-to-end test of the server. I haven't measured network throughput or verified the full recovered build outside its original course environment.

The lesson: a single successful request doesn't tell you how shared state behaves under load. The next test would be to exercise overlapping reads and writes and check that a saturated queue doesn't stall unrelated work.

This is a UCSC coursework case study. It doesn't include the submission, course scaffolding, handouts, or tests.
