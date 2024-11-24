### Time and Rate => Latency and Throughput 
![image](https://github.com/user-attachments/assets/ac0b9c40-6692-493e-b177-f03c101f54d9)

# Latency

response time (client-side latency) = network delay (network latency) + service time (server-side latency)

## Network Latency
* OSI model
* network protocols

## Server-Side Latency
* fast algorithm
* memory vs disk
* parallel
* local cache

## Client-Side Latency
* No-blocking I/O
* message format
* data compression
* CDN
* external cache

# Measure Latency

## Average = sum latency / requests

## Percentiles

`p99`: `99` percent have latency lower than X second?

# Throughput

## Batch Processing
* split large task into smaller ones
* run in parallel

Message Queue
![image](https://github.com/user-attachments/assets/55b8972c-9c3a-4aa1-b0f5-49fbd00c52e8)
