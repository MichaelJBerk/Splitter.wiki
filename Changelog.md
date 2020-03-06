# Splitter 1.0 (42)

It’s been a while, hasn’t it? Well, there’s good reason why this build took so long, and I think you’ll find some _very_ exciting things in this update!
## What's new?
- I’ve retooled what data is displayed in the table, and how it’s displayed:
	- Your “Current” time is your most recent attempt at a segment
	- “Diff” compares “Current” to your previous attempt at the segment. 
		- You can also change this, and have it compare it to your PB instead[^1]. 
	- “Best” is now “PB”, and is updated whenever you make beat it.
	- If this sounds a lot like LiveSplit to you, it should - the intention is to emulate its behavior
- I’ve added a button where you can choose which table columns you want to display. And it saves it to your .split file, too!
- Table Columns can be rearranged (I don’t recall if this was here before or not, but I felt it was worth mentioning)[^2]
- Column and window sizes are now saved with the `.split` file. 
- New “Settings” panel, which serves several purposes:
	- Edit Run Metadata
	- Change comparison
	- Change how diff is rounded - hundredths or tenths
- Probably more “under the hood” stuff that manifests itself in some ways than I can think of right now

In addition, `.split` has changed a lot. I’m including backwards compatibly for now, but **don’t expect it to be in future builds[^3]**.
 
## Known Issues
- None of the new metadata carries over when saving to splits.io
- Cannot save LiveSplit files (yet)
- Saving the number of attempts, and the attempts counter as a whole, aren’t functional yet
- There’s still some redundancy with the old “hide best splits” behavior and the new Column Options window. Suffice to say, I’m going to get rid of them soon
- New Settings and Column Options windows aren’t hidden when hiding UI
- Move all appearance settings to new “settings” popup instead of the menubar 
- 
You can find the roadmap here:
[https://github.com/MichaelJBerk/Splitter/wiki/Roadmap/](https://github.com/MichaelJBerk/Splitter/wiki/Roadmap/)

[If you want to, join the Splitter Slack group](https://join.slack.com/t/splitter-app/shared_invite/enQtOTQ4OTg3OTg3NTQwLTNlMjAyZjZlNzgzNzhkNTMwOTA2MjZkODNlMzM3ZDYwZjY1YTc2ODljZWQzMzJjYjAzOWEwNzU0MWFmODQ3NjM)

[^1]:	Technically, this compares to your _previous_ PB, since when you beat your PB, the current time is now your PB, and therefore the diff would be 00.00, which I’d imagine defeats the purpose of having a diff in the first place. 

[^2]:	And yes, changing the order that the columns appear in table changes them in the “column options” panel

[^3]:	If it does, it’s because I’m too lazy to remove it.