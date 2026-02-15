The forecast output times are defined by a **space-separated list of sections**:
```
<section> [section] [section] ...
```
Each section expands into one or more forecast times.  
The final output is the union of all expanded times.  
Users need to make sure the times are in ascending order.  

### 1. Time String Format
A time_string represents a forecast time (offset from the initialization time).  
It may be written in one of the following forms:
#### 1.1 Integer Forms (Hours)
An integer with no suffix represents hours:
```
6     → 6 hours
12    → 12 hours
0     → 0 hours
```
### 2. Integer With Unit Descriptors
A duration may be written using unit suffixes:  
```
h  → hours
m  → minutes
s  → seconds
```
Examples:
```
1h30m   → 1 hour 30 minutes
45m     → 45 minutes
90s     → 90 seconds
6h15m   → 6 hours 15 minutes
```
Units may be combined in any order, but must follow `<integer><unit>` pairs.

### 3. Sequence Expansion (Range Expression)
A section may define a regularly spaced sequence using:  
`start-stop-step`  
This generates values beginning at `start`, incremented by `step`, and ending at `stop` (inclusive if exactly reached).  
Examples:
```
0-1h-15m
```
expands to:
```
0 15m 30m 45m 1h
```
If `-step` is omitted, a default step of 1 hour is used:   
`7-12` means `7-18-1` and expands to `7 8 9 10 11 12` 
 
**Note: Integer and unit-based forms may be freely mixed**

### 4. The EBNF (Extended Backus-Naur Form) style garmmar:
```
specification   = section , { SP , section } ;

section         = range
                | time_string ;

range           = time_string , "-" , time_string , [ "-" , time_string ] ;
                  (* start-stop[-step] *)

time_string     = integer
                | duration ;

duration        = duration_part , { duration_part } ;

duration_part   = integer , unit ;

unit            = "h" | "m" | "s" ;

integer         = digit , { digit } ;

digit           = "0" | "1" | "2" | "3" | "4"
                | "5" | "6" | "7" | "8" | "9" ;

SP              = " " , { " " } ;
```
