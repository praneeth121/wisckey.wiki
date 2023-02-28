# KeyDB

* Used to store the logical key to physical keys mappings
* (log_key, phy_key) are stored as a record
* phy_key is an increasing seq number
* TODO: Seq Number should be persisted so that it can be used again ( need a load-store mechanism for seq_num)

# ValueDB

* Used to store values
* (phy_key, (log_key, value)) is stored as a record
* Needs GC to delete values


