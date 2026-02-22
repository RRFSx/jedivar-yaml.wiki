## Short description
This PR allows to smartly run different number of mpassit/upp groups at different cycles to accommodate different forecast lengths.

## Details
In regional RRFS experiments, we may want to run `36h` forecasts at `00/12z`, `18h` forecasts at `03/06/09/15/18/21z` and `3h` forecasts at other cycles. 

At `00/12z`, we may use 6 mpassit/upp groups to speed up the post-processing, with each group handling `6` forecast files.  
At `03/06/09/15/18/21z`, it may still be okay to use 6 groups, but with each processing `3`forecast files.  
However, at `01/02/04/05/07/08/10/11/13/14/16/17/19/20/22/23z`, we only have 3 forecast files to process. One group will be enough and the other 5 groups will do nothing. So we don't need 6 groups at all for these cycles.

The current mpassit/upp implementation in rrfs-workflow does not support flexible groups at different cycles. As a result, we must launch 6 (group or meta) tasks during the above 16 short cycles. In this situation, 5 of the 6 tasks simply wait for and then consume resources to do nothing. This really limits the efficient use of our precious computing resources.

The situation gets even more pronounced when we run 168-240 hours (7-10 days) global forecasts (for the Water in the West Atmospheric River Project) at 00/12z while only 6~9 hours forecasts at other cycles.


Further, we would like mpassit/upp tasks to run concurrently along with the long forecasts. For example, completing a 7-day global forecast takes roughly 10 hours. Post-processing could begin as soon as the first few forecast outputs become available, rather than waiting 10 hours for the entire forecast to finish.

All these require us to allow smart/flexible mpassit/upp groups at different cycles based on the need of those cycles.    

We have considered several candidate approaches:

1. Create separate MPASSIT/UPP tasks for different cycles.  
For example, `upp_short`, `upp_medium`, `upp_medium2`, `upp_long`.  
However, this would introduce inconsistent task names across cycles, making the workflow harder to maintain, monitor, and document.

2. Modify the `Rocoto` workflow manager to support a variable number of metatasks by cycle.  
The logic most closely related to metatask expansion can be found in the Rocoto source code at this link:
https://github.com/christopherwharrop/rocoto/blob/79304a1c47a18ee68c45a52799935c481d0d6d56/lib/workflowmgr/workflowdoc.rb#L1037-L1062  
After reviewing the relevant code, it appears that adding this capability would be nontrivial. It would require fundamental changes to Rocoto’s overall design rather than a localized enhancement. Investing significant development effort on this front is likely not justified.

#### 3. Explicitly expand metatasks into concrete tasks in `rrfs.xml` in the workflow generation stage
Inspection of the Rocoto workflow database shows that all metatasks defined in the XML are ultimately expanded into individual tasks internally. All Rocoto operations act on these expanded tasks. For example, `rocotostat` displays concrete task names (`upp_g01`, `upp_g02`, …) rather than the template form (`upp` or `upp_g#group_index#`).

This observation motivates a simpler solution: explicitly generate and write out the expanded tasks directly in `rrfs.xml`.
Doing so provides the required flexibility to vary the number of MPASSIT/UPP groups by cycle. Since we already use Python to generate `rrfs.xml`, implementing this change is preferred.

## Implementation

`POST_GROUP_SIZE` is used to specify the number of forecast files to be processed per mpassit/upp group.  
The final group allows 1.5× this size to absorb leftovers, the first group contains the extra f00h file.

`setup_rocoto.py` automatically generates mpassit/upp groups (eg. `upp_g00, upp_g01, upp_g02, ...`) and provide the associated cycledefs (eg. `prod, post01, ...`) (NOTE: the number of required cycledefs is smaller than the number of mpassit/upp groups).

A related PR has been created to the Rocoto repository: https://github.com/christopherwharrop/rocoto/pull/122, which adds the exclude_hours and valid_hours attributes to cycledef and hence we can has a more readable/maintainable cycledefs as follows:
```
  <cycledef group="ic">  202405060000 202405070000 12:00:00</cycledef>
  <cycledef group="lbc"> 202405060000 202405070000 12:00:00</cycledef>
  <cycledef group="prod">202405060000 202405070000 01:00:00</cycledef>
  <cycledef group="post01" valid_hours="0 3 6 9 12 15 18 21">202405060000 202405070000 01:00:00</cycledef>
  <cycledef group="post02" valid_hours="0 12">202405060000 202405070000 01:00:00</cycledef>
  <cycledef group="post03" valid_hours="0">202405060000 202405070000 01:00:00</cycledef>
```
This Rocoto PR can also significantly simplifies the definition of spinup cycles. We will work on that part in a future PR.
While waiting for the HPC admins to install this Rocoto PR officially, a working `rocoto/1.3.7g` version has been deployed on all supported platforms and integrated into rrfs-workflow.


## More
This PR also allows the customization of mpassit/upp groups through the `POST_GROUP_SPEC` variable.  
`POST_GROUP_SPEC` has the highest priority. If it is defined, the `POST_GROUP_SIZE` setting is ignored.  
Example `POST_GROUP_SPEC` settings:
```
POST_GROUP_SPEC="0-10 11-20 21-30 31-36"
POST_GROUP_SPEC="0-1 2-12 13-24 25-36"
POST_GROUP_SPEC="0-18-3  19-36-3  37-54-3  55-72-3  73-90-3  91-108-3  109-126-3  127-144-3  145-168-3"
```
`POST_GROUP_SPEC` takes a spaces-separated string and each segment follows the format `start`, `start-stop` or `start-stop-step`.


