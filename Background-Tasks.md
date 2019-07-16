A list of task/cron jobs essential for run Basic RUM:

I implemented the tasks in Symfony console commands fashion. 

The tasks should be run in the following order:

1. basicrum:beacon:import
2. basicrum:last-blocking-resource:calculate
3. basicrum:visits:generate

