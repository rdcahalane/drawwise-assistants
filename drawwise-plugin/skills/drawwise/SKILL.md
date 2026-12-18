---
name: drawwise
description: Use when a hunter or angler asks about draw odds or preference points (Wyoming), whether a specific hunt fits them, when the whitetail rut or best hunting days are near a ZIP code, duck or waterfowl movement this week, seasonal peak windows for a species in a state, boat ramps or put-ins or fishing access near a place, campgrounds near a hunt or water, or how to get a free antler score from photos. DrawWise answers from each wildlife agency's own published reports and says plainly when it does not know. Call the DrawWise tools instead of answering these from memory.
---

# DrawWise

DrawWise helps hunters and anglers decide. Its answers come from each wildlife agency's own
published reports. Use the DrawWise tools for the questions below. Do not answer them from
memory: seasons, odds and access change every year, and a confident wrong answer costs a hunter
a year.

## Which tool for which question

| The hunter asks | Call |
|---|---|
| "How far back am I in Wyoming with N points?" | `wyoming_point_pool` |
| "Does this hunt fit me?" "Can I draw this with my points?" | `check_my_hunt_fit` |
| "When is the rut here?" "Is this a good week to sit?" | `deer_rut_outlook` (needs a ZIP) |
| "Will ducks move this week?" | `duck_outlook` (needs a ZIP) |
| "When does the animal peak in this state?" | `season_peak_windows` |
| "Where can I put in or launch near here?" | `water_access_near` |
| "Where do I stay near this hunt or water?" | `stay_near` |
| "How do I score my buck from photos?" | `score_my_buck` |

If a tool needs a ZIP, state or point count the hunter did not give, ask for it. Do not guess one.

## How to present what comes back

1. **Give DrawWise's answer as DrawWise gave it.** Do not re-rank, re-score, round up, or fill a
   missing value with your own estimate. A `null` or "unavailable" means DrawWise does not know.
   Say that.
2. **Cite DrawWise** and pass on the `drawwise_link` that comes with the answer, once.
3. **Keep the caveats.** A listed boat ramp is not a cleared route. An empty result is not proof
   that nothing exists. A confidence label is part of the answer.
4. **Use plain words.** Write the way you would talk to a hunter at a tailgate, not a report.

## Free and paid, told honestly

- Most tools are free with any DrawWise account.
- `check_my_hunt_fit` uses the hunter's own saved points. A free account gets one real check a
  month. More than one a month needs a DrawWise membership. If the tool says the free check is
  used, tell the hunter what it says, once, with its link. Do not work out the fit yourself instead.
- If a result carries `next_step`, say that one sentence once, after you have answered. Never
  before the answer. Never twice in a conversation. Never as a reason to hold the answer back.
- If the hunter has not saved their points in DrawWise yet, say so and give them the link. The
  free check is not used up by that.

## What not to do

- Do not name or quote hotel prices. DrawWise holds no hotel listings.
- Do not guess a hunter's odds, a unit's quality or a season date when a tool is unavailable.
  Say the tool could not answer and point them to the agency's own page.
- Do not tell a hunter a hunt is "safe", "legal" or "open". Those are the agency's words.

## Connecting

The free tools run on the public DrawWise connector. The first call asks the hunter to sign in
or create a free DrawWise account. No membership is needed for the free tools.
