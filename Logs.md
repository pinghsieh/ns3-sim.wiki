## 2/5/2018

### TODO:
1. Collect all results
2. Create a member for counting timely-throughput
## 2/3/2018

### Progress:
1. Finish LDF
- Create a class for centralized scheduler (called RT-scheduler)
- This class should have RT-link-params of all the links
- A scheduling decision = Scheduler controls to which it injects a new packet 
- Upon getting ACK or packet expiry, DcaTxop calls the scheduler to inject a new packet if any
- Delivery debt is updated only at the interval boundary
2. Fix the SIGSEGV problem due to infinite scheduling loop

### TODO:
1. Reproduce results of Sigmetrics version
- Use the same debt function as Sigmetrics paper
- write a batch file and use input arguments to switch between test cases
2. Write a parser file for plotting in MATLAB

## 2/1/2018

### TODO:

1. Implement LDF
- Create a class for centralized scheduler (called RT-scheduler)
- This class should have RT-link-params of all the links
- A scheduling decision = Scheduler controls to which it injects a new packet 
- Upon getting ACK or packet expiry, DcaTxop calls the scheduler to inject a new packet if any
- Delivery debt is updated only at the interval boundary
2. Reproduce results of Sigmetrics version

## 1/31/2018

### Progress:
1. Fix the "missing backoff slot" problem (e.g. originally 8.999us did NOT count as a slot)
2. Change how delivery debt is updated (increase qn every interval)
3. ACK of a dummy packet should not trigger any decrease in delivery debt 
### TODO:

1. Implement LDF
- Create a class for centralized scheduler (called RT-scheduler)
- This class should have RT-link-params of all the links
- A scheduling decision = Scheduler controls to which it injects a new packet 
- Upon getting ACK, DcaTxop calls the scheduler to inject a new packet if any
- Delivery debt is updated only at the interval boundary
2. Reproduce results of Sigmetrics version
## 1/30/2018

### TODO:
1. Test with 10 links and 20 links for DB-DP and FCSMA
- FCSMA, 10links-> Done!
- DB-DP, 10links-> Somehow priority 9/10 does not function correctly

## 1/29/2018

### Progress:
1. FCSMA
- choose a new backoff number whenever RX ends or TX ends, regardless of TX success or failure
- different deficit definition

## 1/28/2018

### Progress:
1. Implement empty packet if no arrival
2. Implement Bernoulli, uniform arrival processes
3. Test 5-link symmetric case

### TODO:
1. FCSMA
- choose a new backoff number whenever RX ends or TX ends, regardless of TX success or failure
- different deficit definition
2. Reproduce results of Sigmetric version


## 1/27/2018

### progress:
1. Configure Wi-Fi default max retransmission count
- Set maxSlrc = max of uint32_t

2. Fix the problem that priority is sometimes not updated correctly
- Solution part I  : also check deadlines before calling StartTransmission()
- Solution part II : need to send an empty packet to claim priority
- Solution part III: do not move up if no transmission

### TODO:
1. Test with 3 links and pn = 0.5
2. Test with more links
3. Implement FCSMA

## 1/26/2018

### Progress:
1. Fix the problem that priority is sometimes not updated correctly
2. Fix the problem that delivery debt does not go down with pn = 1

The root cause is that effective tx duration should be:
 
(TX air time) + (SIFS) + (ACK time) + (DIFS)

Don't forget DIFS!!!
## 1/25/2018

### TODO:
1. Debug why priority update not correct (refer to the log file)

### Progress:
1. Fix backoff = 1 event (in UpdateBackoff()) 
2. Fix RTLinkParams::ChangePriorityIfNeeded, ACT_UP logic
3. Output delivery debt to file


## 1/23/2018

### TODO:
1. Test symmetric case (based on MATLAB settings)
2. Implement FCSMA

## 1/22/2018

### TODO:
1. implement decentralized priority algorithm
- add the new model "RTLinkParams" to a new module "real-time-wireless"
- reference: https://www.nsnam.org/docs/manual/html/new-modules.html
2. check simulation with 3 links

## 1/21/2018

### Progress:
1. check remaining interval time before each transmission 

## 1/18/2018 

### TODO:
1. check debug retransmissions and debt updates with pn > 0
2. clear expired packets
3. check remaining interval time before each transmission 

## 1/17/2018 

### Progress:
1. Verify correctness of deterministic backoff
2. Verify retransmissions with pn = 0
3. Implement pseudo unreliable channels