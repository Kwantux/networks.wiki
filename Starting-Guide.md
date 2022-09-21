# Starting Guide

To create an automatic sorting system or sorting network you need to do
<br />`/net create <network name>`

After doing this you can add all your chests with
<br />`/net component add <type>`

At the moment there are 3 Types of components:
* Input chests - Items in these chests will automatically get transferred into the miscellaneuos chests
* Item chests - These chests have an item as a filter and only items matching the chest's filter will get transferred here
* Miscellaneous chest - If there is no chest for an item type, the leftover items will go here