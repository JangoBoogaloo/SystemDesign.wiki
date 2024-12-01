# Timeout
![image](https://github.com/user-attachments/assets/8f7ffb03-22d1-49ef-ba14-839352077416)

![image](https://github.com/user-attachments/assets/7579f47d-06a6-4789-b218-f8f18c26f788)

# Failure Solution

## Cancel
* Report exception and cancel operation. 
* Useful when failure is not transient.

## Retry
* Perform operation again, immediately or wait a bit. 
* Useful when failure is transient.

## Failover
switch to a redundant or standby system of the same type.
![image](https://github.com/user-attachments/assets/5b61eb4f-c8c1-43a9-a017-1712bd06685d)

## Fallback
alternative system
![image](https://github.com/user-attachments/assets/bcf5f038-ce5d-4175-aad8-e9127f97d48e)

# Retry Solution
![image](https://github.com/user-attachments/assets/6f0bde3f-7425-40bd-8398-0fedd396f640)

## Jitter
![image](https://github.com/user-attachments/assets/0f42ee04-63dc-4cab-95ae-2973a2a04fdb)

## Idempotent
Operation result should be same after many times.

## Non Idempotent
![image](https://github.com/user-attachments/assets/caaf70b9-e160-4804-927c-b0aac37c8539)

## Retry Or Not
![image](https://github.com/user-attachments/assets/c5696745-e09f-4708-8a87-32621c51b2b6)