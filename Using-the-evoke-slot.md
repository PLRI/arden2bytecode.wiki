As of September 2012, it is possible to declare events in the evoke slot of a MLM.

An example would be:

    //...
    data: ...;;
    evoke: every 5 seconds for 99 years starting 2012-01-01;;
    logic: conclude true;;
    action: ...;;
    //...

Using the above evoke slot, the MLM is executed every 5 seconds.  
The syntax of the evoke slot is documented in the Arden Syntax standard.

For the evoke slot, you may as well use:

* Fixed dates or timestamps in ISO format
* Event variables declared in the data slot
* A blank evoke statement
* A combination of duration, "AFTER TIME OF" and an event the time of which is known
* A periodic schedule as above