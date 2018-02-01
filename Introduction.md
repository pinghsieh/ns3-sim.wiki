## Decentralized Priority Algorithm

## Key Challenges
1. Need to check interval boundary before any transmission (including new transmission and retransmissions)

2. Update backoff counter at the beginning of each interval (hence, different from conventional CSMA)

3. Mimic static unreliable channels upon receiving ACKs

4. Handle retransmissions upon receiving physical ACKs

5. Need to update priorities based on interference 

6. Revise the default backoff decrement (rounding issue, e.g. 8.999us)
