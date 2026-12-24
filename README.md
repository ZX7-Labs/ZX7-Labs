<h1 align="center">Forklight</h1>
<p align="center"><em>Where did the two runs diverge?</em></p>

I build small tools to trace how AI agents make decisions.

Imagine two agents looking up a train. Both say it leaves at 9:00. Both are wrong.

| | Run A | Run B |
| --- | --- | --- |
| Timetable opened | Yesterday’s | Today’s |
| Departure listed | 9:00 | 9:30 |
| Answer given | 9:00 | 9:00 |

One agent opened the wrong timetable. The other ignored the right one. A score gives them both zero. A trace tells you what to fix.

**My current question** is how little an agent needs to record for someone else to spot that difference.
