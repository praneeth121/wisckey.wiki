# GC Implementation

* The vector (gc_phy_list) data structure currently stores the obsolete physical keys.
* The keys are updated every time a put or delete method is called on the database.
* Once a GC is completed, the keys will be deleted.
* Steps:
1. Read the Manifest file \& Find the SST files that have more than 40% of garbage 
2. Find the Garbage SST files with consecutive keys
3. For every >=2 Neighbouring Garbage Files, call compaction;
4. Purge the obsolete phy_key's vector

