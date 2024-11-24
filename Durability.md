Once data submitted to system, it is not lost

* Create and maintain `multiple copies` of data

# Backup

## Full Backup - Always Full Copy
* Pros: short restoration time
* Cons: long time creation

## Differential Backup - Difference from Full Backup
* Pros: smaller, shorter creation time
* Cons: longer restoration

## Incremental Backup - Difference from Last Diff
* Pros: small, short creation time
* Cons: long restoration, complicated restoration

# [RAID - Redundant Array of Independent Disks](https://github.com/JangoBoogaloo/SystemDesign/wiki/RAID-%E2%80%90-Redundant-Array-of-Independent-Disks)

* every `write`, data is written to multiple disks => multiple copy
* read is faster, as we can parallel read from many disks

# Replication

# Prevent Data Corruption

## Checksum
* Write a file or data, we `generate checksum` number for file.
* Read file, we verify `checksum`
* Fix corruption by restore from healthy copy
