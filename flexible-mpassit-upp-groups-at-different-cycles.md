In regional RRFS experiments, we may want to run `36h` forecasts at `00/12z`, `18h` forecasts at `03/06/09/15/18/21z` and `3h` forecasts at other cycles. 

At `00/12z`, we may use 6 mpassit/upp groups to speed up the post-processing, with each group handling 6 forecast files.  
At `03/06/09/15/18/21z`, we may still use 6 groups, with each processing 3 forecast files.  
However, at `01/02/04/05/07/08/10/11/13/14/16/17/19/20/22/23z`, we only have 3 forecast files to process and don't need 6 groups at all.

The current workflow mpassit/upp implementation does not support flexible groups at different cycles. As a result, we must launch 6 (group or meta) tasks during those 16 short cycles. In these cases, 5 of the 6 tasks simply wait for and then consume resources to do nothing. This limits the efficient use of our precious computing resources.

The situation gets even more pronounced when we run 168-240 hours (7-10 days) global forecasts (for the Water in the West Atmospheric River Project) at 00/12z while only 6~9 hours forecasts at other cycles.

In addition, we would like mpassit/upp tasks to run concurrently along with the long forecasts. For example, completing a 7-day global forecast takes roughly 10 hours. Post-processing could begin as soon as the first few forecast outputs become available, rather than waiting for the entire forecast to finish.

All these require us to allow flexible mpassit/upp groups at different cycles.  

We have considered several candidate approaches:

1. Create separate MPASSIT/UPP tasks for different cycles.  
For example, `upp_short`, `upp_medium`, `upp_medium2`, `upp_long`.  
However, this would introduce inconsistent task names across cycles, making the workflow harder to maintain, monitor, and document.

2. Modify the `Rocoto` workflow manager to support a variable number of metatasks by cycle
The logic most closely related to metatask expansion can be found in the Rocoto source code at this link:
https://github.com/christopherwharrop/rocoto/blob/79304a1c47a18ee68c45a52799935c481d0d6d56/lib/workflowmgr/workflowdoc.rb#L1037-L1062

After reviewing the relevant code, it appears that adding this capability would be nontrivial. It would require fundamental changes to Rocoto’s overall design rather than a localized enhancement. Given the potential future transition to other workflow managers such as ecFlow or Cylc, investing significant development effort in Rocoto is likely not justified.

#### 3. Explicitly expand metatasks into concrete tasks in `rrfs.xml`
Inspection of the Rocoto workflow database shows that all metatasks defined in the XML are ultimately expanded into individual tasks internally. All Rocoto operations act on these expanded tasks. For example, `rocotostat` displays concrete task names (`upp_g01`, `upp_g02`, …) rather than the template form (`upp` or `upp_g#group_index#`).

This observation motivates a simpler solution: explicitly generate and write out the expanded tasks directly in `rrfs.xml`.
Doing so provides the required flexibility to vary the number of MPASSIT/UPP groups by cycle without modifying Rocoto itself. Since we already use Python to generate `rrfs.xml`, implementing this change is straightforward and low risk.

This PR is to apply this update.






