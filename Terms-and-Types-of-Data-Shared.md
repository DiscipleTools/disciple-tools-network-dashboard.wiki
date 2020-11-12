## Term: Snapshot or Report

Because calculating the totals of contacts and groups according to location and time is computationally expensive for the average Wordpress web server, the Network Dashboard uses a caching strategy. Every morning a new build of a “snapshot” is created and temporarily stored for 24 hours. The “snapshot” is a data package that contains all the total for the current state of the Disciple Tools site.

**Snapshots excel at showing totals and cumulative data.**

## Term: Movement Activity Log

Since the version 2 release, the Network Dashboard logs key events in the Disciple Tools system to a movement activity table. In contrast to the snapshot, which gathers totals of categories of information, the activity log contains the live event feed of movement activity. It’s purpose is to provide prayer efforts with live feeds from networks, and a recent history of activity and pace of events to leaders.

**Activity Logs excel in showing pace and recent activity.**

## Term: Cron Jobs

A cron job is a server term for a task a computer runs automatically at a scheduled time. The Network Dashboard runs a number of these processes in the morning before the work day begins to build snapshots and transfer snapshots and activity logs between the different sites in the network. Whereas, the Network Dashboard takes care of all of the data transfer and scheduling in the background automatically, it is helpful to know that these things are happening. A list of these scheduled tasks can be found at the bottom of the System tab.

**Cron jobs run the automatic synchronization of data between the different network dashboards.**
