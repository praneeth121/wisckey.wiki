# GC Implementation

* The vector (gc_phy_list) data structure currently stores the obsolete physical keys.
* The keys are updated every time a put or delete method is called on the database.
* Once a GC is completed, the keys will be deleted.
* Flow Chart:

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```


