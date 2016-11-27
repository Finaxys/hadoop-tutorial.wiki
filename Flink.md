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

TO CONTINUE 


