In regional RRFS experiments, we may want to run `36h` forecasts at `00/12z`, `18h` forecasts at `03/06/09/15/18/21z` and `3h` forecasts at other cycles. 

At `00/12z`, we may use 6 mpassit/upp groups to speed up the post-processing, with each group handling 6 forecast files.  
At `03/06/09/15/18/21z`, we may still use 6 groups, with each processing 3 forecast files.  
However, at `01/02/04/05/07/08/10/11/13/14/16/17/19/20/22/23z`, we only have 3 forecast files to process and don't need 6 groups at all.

The current workflow mpassit/upp implementation does not support flexible groups at different cycles. As a result, we must launch 6 (group or meta) tasks during those 16 short cycles. In these cases, 5 of the 6 tasks simply wait for and then consume resources to do nothing. This limits the efficient use of our precious computing resources.

The situation gets even more pronounced when we run 168-240 hours (7-10 days) global forecasts (for the Water in the West Atmospheric River Project) at 00/12z while only 6~9 hours forecasts at other cycles.

In addition, we would like mpassit/upp tasks to run concurrently along with the long forecasts. For example, completing a 7-day global forecast takes roughly 10 hours. Post-processing could begin as soon as the first few forecast outputs become available, rather than waiting for the entire forecast to finish.

All these require us to allow flexible mpassit/upp groups at different cycles.  
There are a few candidate methods to do this:  
#### 1. Create different MPASSIT/UPP tasks for different cycles.  
For example, `upp_short`, `upp_medium`, `upp_medium2`, `upp_long`.  
This will cause inconsistent task names across different cycles.

#### 2. Update the `rocoto` workflow manager to allow different number of meta tasks at different cycles
The most relevant with the the metatask expansion in rocoto source codes can be found at:
https://github.com/christopherwharrop/rocoto/blob/79304a1c47a18ee68c45a52799935c481d0d6d56/lib/workflowmgr/workflowdoc.rb#L1037-L1062

By examining relevant rocoto code snippets, we can find that it is not trivial to add this capability as it involves the fundamental change to the overall rocoto design. We may not want to spend significant effort on this since we may transition to ecflow or cylc in the future developments.

#### 3. Explicitly expand and write out all meta tasks as direct tasks in rrfs.xml
Upon the close examination of the rocoto workflow database, we can find that all meta tasks defined in the XML files are all expanded into direct tasks. All rocoto commands deal with those expanded tasks directly. When on use `rocotostat`, one will see the expanded meta tasks instead of the template meta tasks (i.e. `upp_g01`, `upp_g02`, ..., instead of `upp_gXX`).

This inspired us to explicitly expand and write out all meta tasks as direct tasks in rrfs.xml. This gives us the needed flexibility to allow different mpassit/upp groups at different cycles. Since we already use Python codes to write out rrfs.xml, this is a very straightforward change.









