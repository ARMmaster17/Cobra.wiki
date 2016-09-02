The entire algorithm is split into three different tiers. Each tier calculates the data to a new dimension and is used in different ways.
# L0 - Raw Data
## Site:Zone:Lot
### Static
**TS**-Total Spots 
### Inputs 
**CR**-Cars Roaming (inbound)  
**CP**-Cars Parked  
**CO**-Cars roaming (outbound)  
### Computes
**SL**-Spots left: `=TS-(CR+CP)`  
# L1 - Aggregate
## Global
### Static
**TOD**-Time of day. Ranges from 0 to 1,439.  
## Site:Zone:Lot
### Computes
**RPF**-Relative percentage full: `=((CR+CP)/TS)*10`. Relative to position on scale **TOD**.  
**ST**-Vector of times ranging from most full to least full: `=sort(ASEC, RPF:TOD)`  
# L2 - Distribute
## Site:Zone
### Methods
**ON_FULL**: Triggers when zone is completely full and no other lot exists where *is_restricted* is false.
```
iff RPF > ~90% -> ON_FULL()
===========================
integer i = 0;
for each user u in Site.Zone:
    iff u.free(TOD):
        u.request_move_vehicle()
        i = i + 1
        iff i = 3:
            halt
```