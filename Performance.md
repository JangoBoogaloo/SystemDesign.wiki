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

### Message Queue and [Stream Processing Patterns](https://github.com/JangoBoogaloo/SystemDesign/wiki/Streaming-Processing-Patterns)
![image](https://github.com/user-attachments/assets/da98652f-179d-4ca9-a779-8667fc0df3a4)

### [Sharding (Partitioning)](https://github.com/JangoBoogaloo/SystemDesign/wiki/Sharding-(Partitioning)) - Data Store Writes
![image](https://github.com/user-attachments/assets/9aa040de-9c2a-486d-9273-2efe056fa00f)

# Bandwidth 
max rate of data transfer across a path (bits per second)