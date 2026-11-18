# Darts: X01 and Cricket

Choose individual players or teams. The app shows the active team member; each member keeps a complete visit before the next member takes over. Use physical darts and a board.

## X01 setup and scoring

Choose a starting score of **101, 201, 301, 401, 501, 601 or 701**; the default is 301. Select straight out or double out. Every leg in a series uses that saved starting score.

A visit allows up to three darts. Singles, doubles and triples apply to sectors 1–20. Outer bull scores 25; inner bull scores 50. A miss scores zero and consumes a dart. Subtract scored points from the remaining total.

| Checkout mode | Winning throw | Bust |
| --- | --- | --- |
| Straight out | Reach exactly zero | Score more than the remaining total |
| Double out | Reach zero with a double, including inner bull | Overshoot, leave one, or reach zero without a double |

A bust restores the score at the start of the **whole visit**, including earlier darts, and passes the turn.

## Enter darts or a visit total

Choose individual-dart entry or **Visit total**. A visit total is points scored, not the remaining score. If you switch after one or two darts, enter only the points for the remaining darts; submitting ends the visit.

The app checks that the total is physically possible in the darts left. A zero finish in double-out also asks whether the final dart was a double. Impossible totals and darts after a finish are rejected.

Checkout suggestions list legal ordered routes within the remaining darts. Shortest routes appear first, with eight per page. They update after a throw, bust, turn change or undo. An empty list means no finish is possible with the current score and dart budget; it does not mean the player must end the visit.

## Cricket

Targets are **20 through 15, plus bull**. Three marks close a target. A double gives two marks and a triple gives three; bull permits at most two.

In points mode, marks beyond three score the target's value while another side still has it open. Win by closing every target while having at least as many points as every opponent. Equal points favor the first side to close everything.

In no-score mode, excess marks add no points: the first side to close everything wins. Off-target darts still consume a dart. Use individual-dart entry, because a visit's point total alone cannot describe its target marks.

## Cork and first player

Enable **Start with a cork** to select the observed winner of real bull throws. One representative per side throws. Remove bulls and outer bulls before the next throw; tied sides rethrow in reverse order. Cork throws do not score points.

The selected winner starts the first leg. A rematch starts with the losing side and does not reuse the old cork result. References: [NDFC bull rule](https://www.ndfc.ca/news/149532/NEW-NDFC-BULL-RULE-EFFECTIVE-IMMEDIATELY).

## Multi-leg matches

With two players or two teams, choose **2–15 legs to win**. This is first-to-N, so at most 2N−1 legs are played. Later legs start either alternately or with the previous leg's loser. Alternation follows leg number, independently of the winner.

After a leg, check the winner and next starter, then start the next leg. Leg scores and board state reset; the match's leg-win total remains. Team-member rotation continues across legs. Pause and reload preserve this progress.

## Scope and corrections

Undo reverses the last effective input, allowing reentry. A correction that conflicts with a later leg transition is refused; undo dependent later actions first. More than two sides are supported for single-leg free play, not as a tournament format.

The app does not implement double-in, master-out, cutthroat, team-freeze or sets/tournament rules. References: [DRA rulebook](https://www.thedra.co.uk/dra-rulebook) for X01 and [NDA rules](https://ndadarts.com/nda-rules/) for Cricket. Straight-out, no-score and multi-side formats are agreed table choices.
