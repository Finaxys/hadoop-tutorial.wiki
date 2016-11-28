# Introduction 

* Flink is an open source platform for distributed stream and batch data proccessing. 
* The name of flink was seleted to honor the style of this stream and batch processor: in German, the word flink means fast or agile. A logo showing a colorful squirrel was choosen because squirrels are fast. 
* Companies like Zlanado, B&Y, King.com, Otto group are using Flink.

# Flink key Concepts 

## Event Time vs Processing Time

* Event time is the time that an event actually happened in the real world. More accurately, each event is usually associated with a timestamp that is part of the data record itself (e.g., as measured by a mobile phone or a server that emits logs). The event time of an event is simply a timestamp.

* Processing time is the time that the event is observed by the machine that is processing it. The processing time of an event is simply the time measured by the clock of the machine that is processing the event.

## Windows 
Windows are the mechanism to group and collect a bunch of events by time or some other characteristic in order to do some analysis on these events as a whole.

There is a set type of windows : :Time windows, Count windows, Session windows, Triggers

## Checkpointing 

To maintain accuracy, a computation must keep track of state. The underlying technology that Flink uses to address this challenge is called checkpoints.

Keep in mind that checkpoints are also what support Flink’s ability to reprocess data when you choose to do so, not just in the case of a failure. For example, you may want to replay and reprocess the steam of event data because you want to run a new model or do a bug fix. Flink makes this possible.

## Watermarks

When computation is based on event time, how do we know that all events have arrived, and that we can compute and output the result of a window?
Flink achieves this via watermarks, a mechanism to advance event time. Watermarks are regular records embedded in the stream that, based on event time, inform computations that a certain time has been reached. 

## Flink Consistency Level

Assume that we are simply counting user logins within the last hour. What is the count (the state) if the system experiences a failure?

In stream processing world, people distinguish between three different levels of consistency:
• At most once:  no correctness guarantees whatsoever the count may be lost after a failure.
• At least once: At least once, in our setting, means that the counter value may be bigger than but never smaller than the
correct count. So, our program may over-count (in a failure scenario) but guarantees that it will never under-count.
• Exactly once: Exactly once means that the system guarantees that the count will be exactly the same as it would be in the failure-free scenario.

Flink is able to provide exactly once guarantees ( Thanks to checkpoiting feature), low-latency processing, and high throughput all at once.

#Savepoints 

It's a feature that enable Flink users to consciously manage versions of state.
Savepoints are triggered manually by the user (using the Flink command-line tools or the web console) instead of by Flink itself.








