# Spigot-Scoreboard-Builder

The scoreboard builder is used to create scoreboards easily

## Example
```java
Scoreboard scoreboard = new ScoreboardBuilder(ChatColor.RED+"Scoreboard Titel", DisplaySlot.SIDEBAR)
            .setLines(15,ChatColor.BLUE+"Eine Scoreboard line")
            .setBlankLine(14)
            .setLines(13,ChatColor.GREEN+"Hallo")
            .build();

```
The code above will generate a Scoreboard with the following properties:
* It has a red title
* It will be dipslayed at the sidebar
* It will habe a blank line at place 14
* It will habe a line at 13 with green hallo

The methods are pretty much explains themselves on their use.
