# Darts

Open **Games** and choose **X01** to count down to zero or **Cricket** to close targets. Choose players or teams. Start the match to enter scores manually or [connect your GranBoard](#use-a-granboard-3s).

A **visit** is one turn of up to three darts. A **leg** is one game. A **set** groups several legs. In team play, check the name on the scoreboard. One person throws the whole visit.

## X01 setup and scoring

Start at **301** or choose 101, 201, 401, 501, 601 or 701. Each dart reduces the number in the middle. For example, scoring 60 from 301 leaves **241**.

![X01 scoreboard with 121 left and suggested ways to finish](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/darts-desktop.png)

[See the phone layout](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/darts-mobile.png) · [See the tablet layout](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/darts-tablet.png)

### Enter darts or a visit total

- **One dart at a time**. Choose the number and whether you hit a single, double or triple. Tap **Record dart**. Outer bull scores 25, inner bull 50 and **Miss** uses a dart for zero.
- **Visit total**. Enter the points you just scored. In the example above, enter **60**. If you already entered one or two darts, include only the rest of the turn. Saving a total ends the visit.

### Read a suggested finish

With **87** left, **T17 → D18** means triple 17 (51) followed by double 18 (36). The three slots show the darts thrown and a suggested finish. Other routes appear below, shortest first. After each throw, check the new suggestion. If there are none, you can still score.

| Setting | How to win | What causes a bust |
| --- | --- | --- |
| Straight out | Reach exactly zero | Going below zero |
| Double out | Reach zero with a double or inner bull | Going below zero, leaving one or finishing without a double |

A **bust** cancels the entire visit. Your score returns to what it was before the first dart. When entering a total for a double-out finish, confirm whether the last dart was a double.

## Cricket

Enter each dart separately. Close **20, 19, 18, 17, 16, 15 and bull** by making three marks on each. A single gives one mark, a double two and a triple three. Outer bull gives one and inner bull two. Other hits use a dart.

- **With points**, extra marks score while an opponent still has the target open. If you have two marks on 20 and hit double 20, you close it and can score 20. Close all targets and have at least as many points as every opponent to win.
- **Without points**, the first side to close all targets wins.

## Cork and first player

Turn on **Start with a cork** to decide who goes first at the board. One player per side aims for bull. Remove bulls between throws. Tied players throw again in reverse order. Select the winner in setup. These throws don't score. On a rematch, the losing side starts.

## Multi-leg matches

With two players or two teams, turn on **Multiple-leg match**.

| Choose | Example |
| --- | --- |
| First to | **First to 3** ends when someone wins three legs. |
| Best of | **Best of 5** also ends at three wins, even at 3–0. |
| Play in sets | **First to 2 sets**, each **best of 3 legs**, means winning two legs in a set and winning two sets. |

Select who starts each new leg. You can alternate or let the previous loser start. Check the name and tap **Start next leg** or **Start next set**. Leg counts reset at each set. Team members keep rotating.

<details>
<summary>Available match lengths</summary>

For legs alone, choose first to 2–15 or best of 3–29. In sets, choose first to 2–7 or best of 3–13 legs per set, then first to 2–5 or best of 3–9 sets. Best-of choices use odd numbers.

</details>

## Use a GranBoard 3s

1. Turn on the board. Disconnect any other phone or app using it.
2. Start an X01 or Cricket match and open **GranBoard** above the score.
3. Choose the connection for your device.

| Device | What to do |
| --- | --- |
| Android with Chrome | Turn on Bluetooth. Open the HTTPS site, tap **Connect via Bluetooth** and select the board. |
| iPhone or iPad | Join the local Wi-Fi and tap **Connect via relay**. A relay is a nearby computer that connects to the board for you. The site owner must [set it up first](https://github.com/kinouzero/scoretrackrr/wiki/Hosting#optional-granboard-relay-for-iphone). |

Press the board button or tap **Enable board for this turn**. Check that the first hit appears before continuing. Enter a miss by hand if the dart never touched the board.

**After the third dart or a bust**, take your darts out and press the board button. You can also tap **Next player** after a completed visit. Pressing the board button early counts unused darts as misses.

### If the board stops scoring

- **No connection button** — Start the match first. On Android try a Chrome tab. On iPhone or iPad, check Wi-Fi and ask the host whether the relay is available. You can keep score by hand.
- **Wrong hit** — Confirm **Undo** and throw again. To correct an earlier leg, undo later actions first.
- **Between legs or sets** — Remove the darts and press the board button or start the next leg on screen. There's no need to reconnect.
- **After a break** — Hits during a pause are ignored. Stay in the same app to keep the connection. If it drops, wait for reconnection and enable the turn again. Reloading, closing the app, finishing or canceling ends the connection.

### Lights and sounds

Power the board over USB with the AA batteries removed for the lights. A green ring starts a turn. In X01, yellow shows the next suggested target. In Cricket, green marks open numbers and yellow marks numbers that can still score. A full ring can indicate bull.

| What happened | Light |
| --- | --- |
| Single | Hit number |
| Double or triple | Hit number and neighbors in green, yellow and red |
| Outer or inner bull | Green or green and blue |
| Miss or inactive Cricket target | Red |
| Bust | Purple |
| Win | Multicolor animation |

Single, double and triple hits sound once, twice and three times. Bulls, misses, busts and wins have distinct cues. To mute both manual and board entry, turn off **Darts sound effects** under **Settings → Sound**.

[Gran Darts power guide](https://www.gran-darts.com/support/knowledge/connection-keeps-dropping/article) · [LED command reference](https://github.com/Lennart-Jerome/GranBoard-with-Autodarts/blob/d97320b4fe30d5c9810ab29f68b0f579c787a4d3/dev-tools/GranBoard_LED_Control.html).

## Match statistics

The live scoreboard shows the current leg's average and last three completed visits. At the end, check the full match for visits, best score and average, plus X01 busts or Cricket marks. No-score Cricket shows visits and marks.

Double-in, master-out, cutthroat and team-freeze are unavailable. [Darts rulebooks and cork references](https://github.com/kinouzero/scoretrackrr/wiki/Rule-Sources) · [All games](https://github.com/kinouzero/scoretrackrr/wiki/Games)
