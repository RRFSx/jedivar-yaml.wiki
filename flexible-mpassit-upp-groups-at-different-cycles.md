In regional RRFS experiments, we may want to do `36h` forecasts at `00/12z`, `18h` forecasts at `03/06/09/15/18/21z` and `3h` forecasts at other cycles. 

So at `00/12z`, we may use 6 mpassit/upp groups to speed up the post-processing, with each group processing 6 forecast files.  
At `03/06/09/15/18/21z`, we may still use 6 groups, with each processing 3 forecast files.  
However, at `01/02/04/05/07/08/10/11/13/14/16/17/19/20/22/23z`, we only have 3 forecast files to process and don't need 6 groups at all.

The current workflow mpassit/upp implementation does not support flexible groups at different cycles. So we still have to launch 6 (group or meta) tasks at `01/02/04/05/07/08/10/11/13/14/16/17/19/20/22/23z` (16 cycles). In this situations, 5 tasks will wait for and then use resources to do nothing. This limits the efficient use of our precious computing resources.

The situation gets worse when we run 168-240 hours (7-10 days) global forecasts (for the Water in the West Atmospheric River Project) at 00/12z while only 6~9 hours forecasts at other hours.

