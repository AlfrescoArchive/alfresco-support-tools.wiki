# Support Tools for the new Admin Console

## Features
### System Performance
 Live graph of the Memory and CPU usage.

 The graph uses a recursive call to refresh data every 2 seconds, its a lightweight webscript that will execute a JMX bean operation so minimal impact may be noticed on serverside.

 Graph tracing is done using Smoothie library with some minor modifications that I added.

### Log4JSettings
 Change live and easily one class to debug and tail system log remotely with a nice UI and only 2 clicks.



### Live Thread-dump 
Thread-dump generation and comparator to troubleshoot performance problems and deadlocks

### Active Sessions
Checks your db pool usage and allows you to check active usernames.

### Test Transformation
Transformation settings and test transformations.

### Scheduled Jobs 
Review last execution times and cron settings of your jobs, can manually trigger one.