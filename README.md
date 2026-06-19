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

```java
import org.bukkit.Bukkit;
import org.bukkit.scoreboard.DisplaySlot;
import org.bukkit.scoreboard.Objective;
import org.bukkit.scoreboard.Scoreboard;

import java.util.HashMap;
import java.util.Map;

public class ScoreboardBuilder {

    private final String titel;
    private final Map<Integer, String> lines=new HashMap<>();
    private final DisplaySlot displaySlot;

    public ScoreboardBuilder(String titel, DisplaySlot displaySlot) {
        this.titel = titel;
        this.displaySlot = displaySlot;
    }


    public ScoreboardBuilder setLines(int score, String text){
        this.lines.put(score, text);
        return this;
    }

    public ScoreboardBuilder setBlankLine(int score){
        switch (score){
            case 0 -> this.lines.put(score,"§0");
            case 1-> this.lines.put(score,"§1");
            case 2 -> this.lines.put(score,"§2");
            case 3 -> this.lines.put(score,"§3");
            case 4 -> this.lines.put(score,"§4");
            case 5 -> this.lines.put(score,"§5");
            case 6 -> this.lines.put(score,"§6");
            case 7 -> this.lines.put(score,"§7");
            case 8 -> this.lines.put(score,"§8");
            case 9 -> this.lines.put(score,"§9");
            case 10 -> this.lines.put(score,"§1§0");
            case 11 -> this.lines.put(score,"§1§1");
            case 12 -> this.lines.put(score,"§1§2");
            case 13 -> this.lines.put(score,"§1§3");
            case 14 -> this.lines.put(score,"§1§4");
            case 15 -> this.lines.put(score,"§1§5");
        }
        return this;
    }

    public Scoreboard build(){
        Scoreboard scoreboard = Bukkit.getScoreboardManager().getNewScoreboard();
        Objective objective = scoreboard.registerNewObjective("scoreboard", "dummy", this.titel);
        objective.setDisplaySlot(this.displaySlot);
        for (Map.Entry<Integer, String> entry : this.lines.entrySet()) {
            objective.getScore(entry.getValue()).setScore(entry.getKey());
        }

        return scoreboard;
    }

}
```
