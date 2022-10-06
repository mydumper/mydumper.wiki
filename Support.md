Tickets that are label with 'help wanted' or 'invalid' will be close after 1 month of no interaction. We are going to add a comment in the ticket to mark the start point and 1 week before the deadline we are going add another comment. After a month of the start point we are going to close it with a link to this page.


# Core dump
There are several scenarios were will be really useful to get a core dump.
You can get one doing this:
1. Run ulimit -c unlimited before starting my program
2. Run sudo sysctl -w kernel.core_pattern=/tmp/core-%e.%p.%h.%t

Then, create a ticket with the core dump located in /tmp/core-%e.%p.%h.%t to review where and why it failed.

Reference: https://jvns.ca/blog/2018/04/28/debugging-a-segfault-on-linux/