![image](https://github.com/user-attachments/assets/4a033714-c174-4aaf-b68c-0f8f51f05bcf)

# RocksDB
![image](https://github.com/user-attachments/assets/490bfabf-de4e-4b6e-b293-1d065f84db8d)

## RocksDB Write
![image](https://github.com/user-attachments/assets/56424af4-ed07-4ba6-8704-9467643ef8b1)

## RocksDB Read
![image](https://github.com/user-attachments/assets/ce9c6e9b-c12c-4b8a-bf20-d63c1b8990ae)

## Compaction Process
* Run periodically to eliminate duplicate and deleted keys
* When several `SSTable` (Sorted strings table) files are merged together into a bigger `SSTable` file

## LSM-tree vs B-tree
![image](https://github.com/user-attachments/assets/2c34bd9e-63b4-4357-ad5e-83fcfbe36c5d)

### Read vs Write
![image](https://github.com/user-attachments/assets/c8f1e406-b4d6-4595-8c17-3419eb0ace7c)

### Other Optimization

#### Bloom filters

#### Sharding
increase write throughput for both `LSM-tree` and `B-tree` DB

#### Distributed Cache
increase read throughput for both
