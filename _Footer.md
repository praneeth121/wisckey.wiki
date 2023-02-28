# GC Implementation

* The vector (gc_phy_list) data structure currently stores the obsolete physical keys.
* The keys are updated every time a put or delete method is called on the database.
* Once a GC is completed, the keys will be deleted.
* Steps:

```mermaid
graph TD;
    Read the Manifest file \& Find the SST files that have more than 40% of garbage-->Find the Garbage SST files with consecutive keys;
    Find the Garbage SST files with consecutive keys-->For every >=2 Neighbouring Garbage Files, call compaction;
    For every >=2 Neighbouring Garbage Files, call compaction-->Purge the obsolete phy_key's vector;
```


