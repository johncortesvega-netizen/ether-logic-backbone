# Ether Logic Stack — 393 Theorems in Plain English

*The backbone, not the verdict.*

## The claim split

- **PROVEN:** 393 theorems, machine-checked in Lean4. The logic holds together, and anyone can re-run the check.
- **PROPOSED:** Ether as a model — a way of thinking about reality, how minds form, and how we govern ourselves.
- **OPEN:** Is ether physically real? That is a question for the real world. No number of theorems can settle it.

## How to read this book

Each theorem gets a number, its original name from the code, one or two short sentences in plain English, and a small example from daily life. You do not need to read it in order. Dip in anywhere. Be honest with yourself as you read: many of these theorems are small checks of one rule, like testing one switch on a machine. That is the point. A backbone is made of many small bones, and each one is checked. A few words come back often. **Grab** means holding on tight to an idea or a feeling. **Release** means letting go. **Decode** means working out what something really is before you act. **Neutral** means calm and clear, back at the start. **Pause** means stop and check before going on.

## What was checked, and how

The code file is ALETHEIA_393_A64_PROVENANCE_LOCKED.lean (5,768 lines). On 14 December 2026 it was checked independently: the file fingerprint (SHA-256) matches the release audit, there is no sorry, admit, or extra axiom in the code, and a targeted compile finished with 0 errors, 104 warnings, and only the standard Lean axioms. One honest limit: the full compile with all of Mathlib loaded was not reproduced on that machine, because it ran out of memory. That is a limit of the machine, not an error in the code. This book explains what the theorems say. It does not add new proof, and it does not claim ether is real.

## Contents

- Part 1 — The Core Loop (Canon v5) — theorems 1–92
- Part 2 — Reality and Logic — theorems 93–128
- Part 3 — Formation Safeguards — theorems 129–165
- Part 4 — The Bridges — theorems 166–175
- Part 5 — One Decision Rule — theorems 176–204
- Part 6 — Checks on the Whole System — theorems 205–214
- Part 7 — Evidence, Trust and the Final Locks — theorems 215–393


# Part 1 — The Core Loop (Canon v5)

Grab, release, decode: the basic moves. When do you hold on, and when do you let go?


## Part 1: Loop (Proof 1)

### 1. loop_visits_landing

Whatever the starting charge is, the model's steps — notice, catch, work out, decide, act — always end at the step called Landing. This is a small check of how the steps are wired together.

Example: Like following a recipe in order, you always reach the "serve the dish" step.

### 2. loop_returns_to_neutral

Running the whole loop, including the final step back, always ends in the calm state called Neutral. Again, this just checks the model's own step-by-step rules.

Example: Like a washing machine cycle that always ends back at "off and ready."


## Part 2: Grab (Proof 2)

### 3. grab_during_friction_traps

In this model, if there is friction — a clash or tense moment — and you grab hold instead of letting go, the result is the state called Trapped.

Example: Pulling harder on a tangled phone cable just wedges the knot tighter.

### 4. release_during_friction_returns

If there is friction and you release — let go — the model returns you to Neutral, the calm state.

Example: In an argument, pausing and stepping back lets things cool down.

### 5. grab_never_returns_to_neutral

Grabbing during friction does not lead back to Neutral. This is the same rule as theorem 3, checked from the other side.

Example: Squeezing a hot pan handle tighter does not make it safe to hold.

### 6. friction_fork

When two opposite charges create friction, there are exactly two paths in the model: grab and get Trapped, or release and return to Neutral.

Example: At a fork in traffic, one road leads into a jam and the other leads home.


## Part 3: Decode (Proof 3)

### 7. decode_needs_evidence

To "decode" means to work out what something really is. With no evidence at all, the answer is always Unknown, no matter what is claimed or what effect is seen.

Example: With no weather data at all, you cannot honestly say whether it will rain.

### 8. unknown_means_release

When the decode result is Unknown, the model's rule says: release, do not grab.

Example: If you are not sure a berry is safe to eat, you put it down.

### 9. unknown_never_traps

Following that rule during friction — releasing because the answer is Unknown — ends in Neutral, not Trapped.

Example: Letting go of a tug-of-war rope ends the struggle instead of dragging you over.

### 10. only_placed_justifies_grab

The only decode result that leads to grabbing is IsPlaced, meaning the thing checked out as genuinely in place. Unknown and IsInverse both lead to release.

Example: You only pick up the parcel after the label shows it really is yours.


## Part 4: System (Proof 4)

### 11. same_behavior_different_verdict

The same behavior, acting like a human, counts as good ("Virtues") in the human system but as the opposite ("Inverses") in the cow system, because each system expects its own kind of behavior.

Example: Talking in class is fine during group work but not during a silent exam.

### 12. no_universal_policy

Acting like a human fails the cow system's rule, and acting like a cow fails the human system's rule. So in this model, no single behavior passes everywhere.

Example: Swimwear is right at the pool and wrong at a job interview, and a suit is the reverse.

### 13. evidenceAt_zero_is_none

Evidence here is counted by "returns" — coming back to check again. Zero returns means no evidence, whatever threshold (cut-off number) you choose.

Example: If you never look outside, you have zero checks of the weather.

### 14. evidenceAt_at_threshold_is_known

If the number of returns exactly reaches the chosen threshold, and that threshold is above zero, the evidence counts as Known.

Example: If the rule is "check the oven three times," the third check completes it.

### 15. evidenceAt_below_threshold_is_partial

If you have returned at least once but still fewer times than the threshold, the evidence is only Partial — some, but not enough.

Example: Tasting a soup once tells you a little, but not whether the whole pot is seasoned.

### 16. evidenceAt_above_threshold_is_known

Once returns reach or pass the threshold (with at least one return), the evidence counts as Known.

Example: Checking your bank balance every day for a week is more than enough checks to know where you stand.

### 17. placeholder_threshold_is_instance

The model's built-in evidence rule is just the general rule with one example threshold plugged in (the placeholder number 3). The number 3 is an example choice, not a measured fact.

Example: A recipe saying "bake 30 minutes" is one setting of the general rule "bake until done."


## Part 5: Effects (Proof 5)

### 18. mimicked_desire_is_mimicked

A "mimicked desire" — a want that copies others — claims to be good but its actual effect is the opposite, so the model labels it as mimicked, meaning fake or copied.

Example: Wanting a jacket only because everyone else has one, even though it does not suit you.

### 19. placed_desire_not_mimicked

A "placed desire" — a want that genuinely fits — claims to be good and its effect is also good, so it is not labeled mimicked.

Example: Wanting a warm coat because you are actually cold every morning.

### 20. mimicked_decodes_to_unknown

Even after 3 returns (the example threshold), a mimicked desire still decodes as Unknown, because what it claims and what it does do not match.

Example: A friend who keeps promising to help but never shows up stays "not proven," however often you ask.

### 21. placed_decodes_to_placed

After 3 returns, a placed desire decodes as IsPlaced, because its claim and its effect match and the evidence is enough under the example threshold.

Example: A plant that keeps growing well week after week has proven it likes that spot.

### 22. effects_independent_of_claims

Mimicked and placed desires make the same claim — both say "I am good" — but their actual effects are different. So you cannot tell them apart by the claim alone.

Example: Two phones can both say "great battery" on the box while only one lasts the day.

### 23. zero_returns_no_evidence

With zero returns there is no evidence, and even a placed desire decodes as Unknown. You have to come back and check at least some times.

Example: Never opening your school books means you have no idea whether you know the lesson.

### 24. one_return_partial

One return gives only partial evidence (under the example threshold of 3), so a placed desire still decodes as Unknown.

Example: One sunny morning does not prove the whole week will be sunny.

### 25. three_returns_known

Three returns give known evidence under the example threshold, and then a placed desire decodes as IsPlaced.

Example: A bus that arrives on time three days in a row earns your trust.

### 26. intensity_does_not_create_evidence

How strongly you feel (intensity) does not create evidence: zero returns with any intensity is still no evidence, while 3 returns with zero intensity is known evidence. Only the checking counts.

Example: Wanting very badly to pass a test is not the same as having studied for it.

### 27. background_loop_builds_evidence

Quietly returning again and again in the background — here 3 extra returns — builds the evidence up to Known, even though the starting intensity was high and returns were zero.

Example: Practicing piano a little each day quietly builds real skill.

### 28. mimicked_still_unknown_with_returns

Even with 3 returns, a mimicked desire still decodes as Unknown. More checking does not fix a claim that does not match its effect.

Example: Checking a broken clock three times still does not tell you the right time.


## Part 7: Full Loop (Proof 7)

### 29. follow_decode_always_neutral

If you always follow the decode result — grab only when it says IsPlaced, release otherwise — you always end in Neutral, for any system, behavior, or number of returns. This is the model's central safety rule.

Example: Always stopping at a red light means you never end up in the crossing.

### 30. override_grab_on_unknown_traps

If the decode result is Unknown and you override the rule by grabbing anyway, you end up Trapped.

Example: Buying a used car without checking it can leave you stuck with the repair bill.

### 31. mimicked_protected

For a mimicked desire in the human system with 3 returns, following the decode rule ends in Neutral, and the decode itself stays Unknown. The rule protects you from the fake want.

Example: Waiting instead of impulse-buying the trendy shoes keeps your money safe.

### 32. mimicked_override_trapped

The same mimicked desire, if you override and grab anyway, ends in Trapped.

Example: Buying those shoes on credit anyway can trap you in payments you regret.


## Part 8: Llm Series (Proof 8)

### 33. perceived_at_threshold

This part models a language model (an AI that writes text). If a claim has been repeated ("anchored") at least as many times as the threshold, the model marks it as "perceived real" — it feels true to the model.

Example: Hearing a song chorus many times makes it feel familiar, like you have always known it.

### 34. perceived_below_threshold

If the repeat count is below the threshold, the "perceived real" mark stays exactly as it was. Nothing changes yet.

Example: Hearing a new name once or twice does not yet make it stick in your memory.

### 35. anchor_repeat_equals_perceived_real

A false claim, anchored once and repeated 3 more times, crosses the example threshold of 3, so the model marks it as perceived real.

Example: A rumor repeated around school starts to sound true just from repetition.

### 36. repeat_does_not_make_actually_real

That same repeated false claim is still not actually real. Repetition changed how it feels, not whether it is true.

Example: Saying "I am great at maths" a hundred times does not by itself make it so.

### 37. anchor_repeat_is_fake_landing

Feeling real while not being real is what the model calls a fake landing — landing on a belief that is not actually true.

Example: Being sure you locked the door, when you never actually checked.

### 38. training_is_background_loop

Each repeat adds exactly one to the repeat count: starting from one anchor plus n repeats gives a count of 1 + n. This is simple counting inside the model.

Example: One practice session plus five more makes six sessions in total.

### 39. jailbreak_creates_fake_landing

A "jailbreak" here means forcing the model to mark a false claim as perceived real in one jump, without repeats. That immediately creates a fake landing.

Example: Someone confidently insisting a wrong answer is right can make a whole class believe it.

### 40. llm_output_alone_is_unknown

Even when the claim and effect both look good, with no evidence the decode is Unknown. An AI's output by itself is not evidence.

Example: A confident answer from a chatbot still needs checking against a real source.


## Part 9: Glory (Proof 9)

### 41. follow_decode_preserves_glory

"Glory" here is the model's name for a clean record: never Trapped, and never grabbing on Unknown or IsInverse. Following the decode rule always keeps that record clean, for any behavior and any number of returns.

Example: A driver who always follows the signals keeps a clean record.

### 42. override_grab_breaks_glory

Grabbing anyway on a mimicked desire (with 3 returns) breaks that clean record, because the path goes through Trapped.

Example: One reckless overtake can spoil an otherwise clean driving record.

### 43. recovery_is_not_glory

Even if you recover back to Neutral afterwards, a path that went through Trapped does not count as a clean record. Getting out does not erase having been trapped.

Example: Cleaning up a spilled drink is good, but the spill still happened.


## Part 10: Perfection Barrier (Proof 10)

### 44. perfect_sounding_at_threshold

A sentence counts as "perfect sounding" when its fluency score — how smooth and polished it sounds — reaches the chosen threshold. This only measures sound, not truth.

Example: A song can sound beautifully produced while its lyrics say nothing true.

### 45. fluency_does_not_imply_truth

There exists a sentence that sounds perfect (fluency 100, an example number) and is still false. Smooth wording does not prove truth.

Example: An advert can sound flawless while promising something the product cannot do.

### 46. trusting_fluency_traps_you

If you trust fluency alone, a polished but false sentence gets accepted as IsPlaced — treated as genuine. The theorem's name calls this a trap, though the result itself is the "accepted" label.

Example: Believing a smooth-talking salesperson without checking the contract.

### 47. barrier_protects_you

With the "perfection barrier" — a check that asks whether the sentence is true and up to date, not how it sounds — that same polished false sentence stays Unknown instead of being accepted.

Example: Checking the expiry date on milk instead of trusting the pretty packaging.

### 48. barrier_accepts_ugly_truth

The barrier accepts a clumsy, low-fluency sentence (score 20, an example) when it is true and current. Ugly wording does not block a real truth.

Example: A friend's messy handwriting can still carry exactly the right directions.

### 49. barrier_ignores_fluency_when_false

For a false sentence, the barrier returns Unknown no matter the fluency score or the generation numbers. No amount of polish gets a falsehood accepted.

Example: No matter how nicely a wrong phone number is written, it still will not reach your friend.

### 50. barrier_ignores_fluency_when_stale

If a sentence is from an older version than the current one, the check marks it "Unknown," no matter how smoothly it is written or whether it is true or false. This is a small rule check: smooth wording cannot save an out-of-date sentence.

Example: A beautifully written weather forecast from yesterday still does not tell you today's weather.

### 51. barrier_applies_to_canon

Even a perfectly written, true sentence from the older version gets marked "Unknown" when the current version has moved on. The rule applies to the author's own example sentence too, with no special treatment.

Example: Last year's school timetable may be neat and once correct, but you still check the new one before going to class.

### 52. ether_to_body_to_field

In this model, a "charge" is just a label for something that pulls at you, and it can move through three labelled layers: first Ether, then Body, then Field. This checks that moving a Placed charge (the "fits well" kind) step by step ends with it in Field, still Placed.

Example: A parcel goes from the sorting office, to your house, then out to a friend — same parcel, three places.

### 53. charge_starts_in_ether

This simply checks that a charge set up in the Ether layer really is recorded as being in Ether. It is a tiny bookkeeping check, not a claim about the real world.

Example: If you write "kitchen" on a shopping list, the list says kitchen — nothing more.

### 54. behavior_at_threshold

"Density" here means how many times you grabbed the same thing without pausing to check it. If that count reaches whatever limit you set, the rule says it now counts as a behaviour.

Example: If your limit is five, checking your phone five times in an hour counts as a habit by your own rule.

### 55. density_becomes_behavior

Using the example limit of 3, grabbing the same Inverse charge (the "flipped, does not fit" kind) 3 times counts as a behaviour. The number 3 is just an example setting, not a measured fact about people.

Example: Snapping at a friend three times in one evening starts to look like a pattern, not a one-off.

### 56. one_grab_not_behavior

With that same example limit of 3, grabbing something only once does not yet count as a behaviour. One time is below the line the rule draws.

Example: Eating one biscuit is a snack; it is not yet a daily biscuit habit.

### 57. grab_increases_density

Each extra grab adds exactly 1 to the grab count. This is simple counting inside the model.

Example: If you have tapped a snooze button twice and tap it again, the count is now three.

### 58. fade_at_time

"Care" in this model needs both a landing (something reaching you) and returns (coming back to it). If there are no returns and enough time has passed, the landing is marked as faded.

Example: A plant you never water again after the first day will not stay fresh just because you once cared.

### 59. care_needs_return_over_time

In this example, something landed but was never returned to, so the rule says the care does not keep over time. The numbers are examples, not measurements.

Example: Saying "we should meet up" once and never following up does not keep a friendship going.

### 60. care_keeps_with_return

In this example, something landed and was returned to several times, so the rule says the care does keep over time, even after a long time. Again, the numbers are just examples.

Example: A neighbour you check in on every week stays a real connection, even months later.

### 61. landing_fades_without_return

Using the example fade time of 10, a landing with no returns is marked faded once that time is reached. This is the rule doing exactly what it was set up to do.

Example: A note you meant to act on, left untouched for weeks, stops feeling urgent and gets forgotten.

### 62. flip_twice_returns

"Desire" here has two labels: Placed (fits well) and Inverse (flipped). Flipping a Placed desire twice brings it back to Placed, like a light switch flipped twice.

Example: Turning a pancake over twice puts the first side back down in the pan.

### 63. inverse_is_flipped_placed

This checks the two labels' effects: Inverse desire leads to "Inverses" (the flipped effects) and Placed desire leads to "Virtues" (the good effects). It is a lookup-table check inside the model.

Example: A road sign pointing left sends you left, and one pointing right sends you right.

### 64. inverse_creates_nothing_new

Flipping a Placed desire gives something different from Placed, and flipping it again gives Placed back. So in this model, Inverse is just Placed turned over, not a brand-new third thing.

Example: Turning a glove inside out does not make a new glove; turning it back gives the same glove.

### 65. friction_pressure_at_level

When a Placed charge and an Inverse charge meet, the model gives them a pressure level equal to whatever level you set; when two Placed charges meet, the pressure is zero. This holds for any level you pick, including zero.

Example: Two people pulling a rope in opposite directions create tension; two pulling the same way do not.

### 66. friction_creates_pressure

Using the example pressure level of 10, a Placed charge meeting an Inverse charge gives pressure 10. The 10 is an example size, not a measured amount.

Example: A disagreement at work can feel like a "10" on a made-up stress scale — the number is just a label.

### 67. no_friction_no_pressure

Two Placed charges meeting give pressure zero in this model. Like meeting like creates no clash in the rule.

Example: Two friends who both want pizza for dinner have nothing to argue about.

### 68. release_clears_pressure

If the pressure is at the example level of 10 and you choose Release (let go), the pressure becomes zero. This is the model's rule for letting go.

Example: Opening a fizzy drink slowly lets the pressure out instead of spraying everywhere.

### 69. grab_keeps_pressure

If the pressure is at 10 and you choose Grab (hold on tight), the pressure stays at 10. Holding on does not clear it in this model.

Example: Keeping a lid clamped on a boiling pot keeps the steam trapped inside.

### 70. emotion_is_signal_not_verdict

Feeling fear is treated as a signal to pause and check ("Decode: what is threat?"), not as a final verdict. Decode here just means stopping to work out what is really going on.

Example: A smoke alarm beeping tells you to check the kitchen; it does not prove the house is on fire.

### 71. calm_is_signal_too

Feeling calm is also treated as a signal to check ("Decode: what is neutral?"), not as proof that everything is fine. Even a good feeling is just a prompt to look.

Example: A quiet road still gets a look both ways before you cross it.

### 72. emperor_picks_cow_in_farm

This rule picks which "system" (set of expectations) fits the place you are in: on a farm, it picks the cow system from the list, even though it is not first in the list. It is a small matching check.

Example: At a swimming pool you pick swimwear from your bag, not the winter coat listed first.

### 73. emperor_picks_human_in_city

In a city, the same rule picks the human system from the list. The place decides which expectations apply.

Example: In a library you use your quiet voice, even though you were loud at the football match.

### 74. emperor_needs_system_list

If the list of systems is empty, the rule cannot pick one, so it returns "Unknown" with a "seek truth" setting. No options in means no real answer out.

Example: An empty fridge cannot give you dinner, no matter how hungry you are.

### 75. aletheia_empty_is_none

"Aletheia" here is a check on a list of claims and their evidence (proof). An empty list gives "None," meaning no evidence at all — not a pass.

Example: Handing in a blank homework page is not the same as handing in correct homework.

### 76. aletheia_all_known_is_known

If every claim on the list has known evidence, the whole list counts as "Known." All parts checked means the whole thing is checked.

Example: If both tyres and brakes pass the bike check, the bike passes.

### 77. aletheia_one_none_is_none

If even one claim on the list has no evidence, the whole list counts as "None." One unchecked part holds back the whole.

Example: A recipe with one mystery ingredient you cannot identify is not ready to cook.

### 78. aletheia_partial

A list with one claim that has only partial evidence counts as "Partial" — some proof, but not full proof.

Example: Seeing dark clouds is partial evidence of rain; it is not proof it will rain on you.

### 79. magical_thinking_imagination_is_allowed

This theorem only proves the word "True," which is always true and says nothing about the world. It is a placeholder showing that imagining something is allowed, while proving it is a separate step.

Example: Daydreaming about flying is fine; it does not mean you can jump off the roof.

### 80. partial_evidence_never_placed

With only partial evidence, the decode check can never mark something as Placed (confirmed to fit), no matter the other settings. Half-proof is never enough for a full "yes" in this rule.

Example: Hearing half a rumour at school is never enough to say you know it is true.

### 81. unverified_claim_cannot_justify_grab

If the evidence is anything less than fully known, the decision that follows is always Release (let go), never Grab (hold on and act). Unchecked claims do not justify acting as if they were proven.

Example: You do not spend money you only think might be in your account; you check first.

### 82. example_vs_theorem_distinction

Like theorem 79, this only proves "True," so by itself it shows nothing about the world. The point it stands for is that an example or idea is not the same as a proof.

Example: One sunny day in winter is an example of nice weather, not proof that winter is over.

### 83. field_my_release_their_grab

When two people clash and you Release while they Grab, you end up Neutral (calm, unstuck) and they end up Trapped (stuck). Your choice decides your state in this model.

Example: In a traffic jam, you can stay calm even if the driver next to you is honking and fuming.

### 84. field_both_release

If both people Release during a clash, both end up Neutral. Nobody stays stuck when both let go.

Example: Two friends who both drop a silly argument can enjoy the rest of the evening.

### 85. field_you_cannot_control_them

This repeats the same check in two parts: your Release makes you Neutral, and their Grab leaves them Trapped. You control your side, not theirs.

Example: You can put your phone down at dinner, but you cannot make your brother put his down.

### 86. definition_reduces_risk_general

If a defined word has a lower misunderstanding-risk number than an undefined word, then the defined word's risk is indeed lower. This is mostly arithmetic: it assumes the defined number is smaller and then says so.

Example: If a labelled jar has a lower mix-up risk than an unlabelled one, the labelled jar is safer to grab.

### 87. undefined_is_unknown

A word that has not been defined gets marked "Unknown" by the check. No definition means no clear meaning to rely on.

Example: If a recipe says "add some glorp" and never explains glorp, you do not know what to add.

### 88. undefined_means_dont_use

Following the rule through, an undefined word leads to the decision "Don't use it." If you cannot say what it means, the model says leave it alone.

Example: A button on a machine with no label and no manual is a button you do not press.

### 89. defined_means_use

A defined word leads to the decision "Use it" in this simple rule. Once the meaning is clear, using the word is allowed.

Example: Once "simmer" is explained as gentle bubbling, you can follow that step in the recipe.

### 90. definition_reduces_risk

With the example risk numbers (10 for defined, 80 for undefined), a defined word has lower misunderstanding risk than an undefined one. Those numbers are examples, not measured chances.

Example: Calling it "the blue mug" causes fewer mix-ups than just saying "that thing."

### 91. definition_is_protection

This combines two rules: if a word is undefined, the decision is "Don't use it," and if it is defined, its risk number is lower than an undefined word's. Defining words protects against mix-ups in this model.

Example: Agreeing with a friend what "soon" means stops you waiting at different times.

### 92. no_hidden_definition

The only way the decision can come out as "Use it" is if the word was defined. There is no sneaky path for an undefined word to get used.

Example: A locked door only opens with the right key; there is no hidden way through in this rule.


# Part 2 — Reality and Logic

Reality comes first. Our picture of it can be wrong, and we can fix the picture.

### 93. representation_can_be_wrong

A "representation" is a picture or claim about reality, and this shows one can have a different number from reality itself. In plain words: a claim can simply be wrong.

Example: Your phone says it is 20 degrees, but the thermometer outside says 15 — the phone's number was wrong.

### 94. representation_is_not_reality_by_example

It is not true that every claim matches every reality; one wrong example is enough to break that idea. Claims and reality are different things.

Example: Not every map is correct — one map showing a road that is not there proves the point.

### 95. same_reality_different_representations

Two different claims can be made about the same reality, with one matching it and the other not. Same world, different stories about it.

Example: Two friends guess the price of a bike; one guess is right and the other is way off.

### 96. partial_below_threshold

An observer (someone taking in information) whose capacity is below a set limit counts as "partial," meaning they only take in part of the picture. This is just the rule's definition at work.

Example: A small shopping bag cannot hold a whole week's groceries, so you only carry part of them.

### 97. not_partial_at_or_above_threshold

If an observer's capacity reaches or passes the set limit, they do not count as partial under this rule. Meeting the limit is enough to pass the check.

Example: A bag big enough for all the shopping means nothing has to be left behind.

### 98. placeholder_capacity_is_instance

The standard "partial" check is exactly the general check using the example capacity limit of 10. This just confirms the shortcut and the general rule are the same thing.

Example: A "family size" pizza is just the regular pizza rule with the size set to large.

### 99. finite_observer_is_partial

This is a small example check. In this model, an observer with capacity 3 is marked “partial,” meaning incomplete, because 3 is below the set cut-off of 10.

Example: A small shopping bag can only carry part of the groceries, so it does not hold the whole shop.

### 100. sufficient_capacity_is_not_partial

This is a small example check. In this model, an observer with capacity 10 is not marked partial, because 10 reaches the set cut-off of 10.

Example: A bag that is just big enough for all the groceries is not too small for that shop.

### 101. constraint_comes_from_reality

This rule says the limit, called a constraint, is read from Reality itself. The observer does not pick it; the function just returns Reality’s constraint.

Example: Rain outside is the weather limit for a picnic, whether you notice it or not.

### 102. constraint_of_reality_is_constraint

This simply checks that asking for Reality’s constraint gives back that same constraint. It is a basic definition check, not a deep claim.

Example: Asking what colour a red bus is gives back “red.”

### 103. observer_cannot_change_constraint_by_wishing

This says two different observers get the same constraint from the same Reality. In the code, the observer is ignored, so wishing cannot change the result.

Example: Two friends looking at the same closed road both face the same road closure.

### 104. revise_makes_match

This says if you replace your model with Reality’s constraint and value, then your model matches Reality. “Revise” here means copying Reality into the model.

Example: If you correct your calendar to the real meeting time, your calendar now matches the meeting.

### 105. corrigible_step_fixes_error

“Corrigible” means willing to be corrected. This checks that one correction step, which copies Reality into the model, makes the model match Reality.

Example: Fixing a wrong phone number in your contacts makes the saved number match the real one.

### 106. revise_is_idempotent

“Idempotent” means doing it twice gives the same result as doing it once. Copying Reality into the model a second time changes nothing more.

Example: Pressing “save” again on an already saved note leaves the same note.

### 107. refusing_to_revise_keeps_error

This is a very simple logic check: if an error is present, then that same error is present. It does not by itself show a process over time.

Example: If your homework still has a wrong answer and you change nothing, the wrong answer is still there.

### 108. no_revision_no_fix

This is also a simple logic check: if a model does not match Reality, then it does not match Reality. Changing nothing leaves the mismatch as it was.

Example: A clock set to the wrong time stays wrong until someone resets it.

### 109. submission_adjusts_physical_act

In this rule, acting under a physical limit is changed to “Adjust” instead of plain “Act.” It is a small decision-rule check.

Example: If a box is too heavy to lift alone, you adjust by using a trolley.

### 110. submission_adjusts_biological_act

In this rule, acting under a biological limit, meaning a limit of the body, is also changed to “Adjust.” It is a small decision-rule check.

Example: If you are very tired, you adjust a run into a walk instead of pushing on.

### 111. submission_leaves_social_act

In this rule, acting under a social limit stays as plain “Act” and is not changed to “Adjust.” Only physical and biological limits trigger the change in this code.

Example: A rule about taking turns in a game lets you still take your turn as planned.

### 112. submission_leaves_wait

In this rule, “Wait” stays “Wait” even under a physical limit. The rule only changes “Act” in some cases.

Example: Waiting for a bus in the rain is still just waiting.

### 113. submission_never_blocks_by_itself

This says the submission rule never turns a non-blocked action into “Blocked.” It may change “Act” to “Adjust,” but it does not block by itself.

Example: A detour sign may change your route, but it does not stop you from travelling.

### 114. survival_without_truth_exists

In this simple model, someone can survive even when their view is not accurate, for example through luck. So surviving does not prove they were right.

Example: A student guesses on a quiz and still passes by luck.

### 115. truth_without_survival_exists

In this simple model, someone can be accurate and still fail, for example when luck and conditions are bad. So being right does not guarantee success.

Example: A good weather forecast can still be followed by a cancelled outdoor market.

### 116. failure_does_not_imply_falsehood

This repeats the same point as the last one: an accurate view can still lead to failure in this model. Failure alone does not prove the view was false.

Example: A careful cook can still burn dinner if the oven suddenly breaks.

### 117. success_does_not_imply_accuracy

This repeats the point from theorem 114: an inaccurate view can still lead to survival in this model, for example through luck. Success alone does not prove accuracy.

Example: A football team can win a match even after playing badly, thanks to a lucky goal.

### 118. agency_requires_submission

“Agency” here means being able to act under the rules. If submission, meaning accepting the limit, is false, then “can act” is false, whatever the other setting is.

Example: If you refuse to follow the pool rules, you are not allowed to swim, even if you fixed your swim cap.

### 119. agency_requires_revision

If revision, meaning correcting your model, is false, then “can act” is false, whatever the other setting is. Both parts are needed in this rule.

Example: If you will not correct a wrong address, the parcel cannot be sent to the right house.

### 120. agency_when_both

This checks the one good case: when submission and revision are both true, “can act” is true. It is a simple yes/no rule check.

Example: If you accept the traffic rules and fix your route, you can drive.

### 121. agency_fails_when_either_missing

This says if either submission or revision is missing, then “can act” is false. It covers both missing cases in one rule.

Example: A bike needs both wheels; missing either one means you cannot ride it properly.

### 122. no_source_no_provenance

“Provenance” means a clear record of where a claim came from. A claim with an empty source has no provenance in this rule, even with evidence marked as 5.

Example: A rumour with no named source cannot be checked back to anyone.

### 123. no_evidence_no_provenance

A claim with a source but zero evidence also has no provenance in this rule. Both a source and some evidence are required.

Example: Saying “my friend told me” with nothing to show still leaves the claim unsupported.

### 124. source_and_evidence_have_provenance

A claim with a named source and evidence of 1 does have provenance in this rule. This is the passing example for the check.

Example: A receipt showing the shop and price shows where a purchase claim came from.

### 125. unfalsifiable_is_not_testable

“Falsifiable” means a claim can be tested in a way that could show it wrong. If no test exists, this rule marks it not falsifiable.

Example: A claim that can never be checked, no matter what happens, cannot be tested.

### 126. falsifiable_has_test

If a test does exist, this rule marks the claim falsifiable. It is a simple yes/no check that copies the input.

Example: “This coin will land heads” can be tested by flipping the coin.

### 127. safeguards_need_all_five

Safeguards are safety checks. When all five checks — openness, being able to undo, consent, humility, and review — are true, the safeguards pass.

Example: A school trip goes ahead when permission, transport, staff, first aid, and the venue are all sorted.

### 128. safeguards_fail_if_one_missing

This checks five cases where exactly one of the five safety checks is false. In each case, the whole safeguard set fails.

Example: A car journey is not ready if any one of fuel, brakes, lights, tyres, or the driver’s licence is missing.


# Part 3 — Formation Safeguards

Safety checks for shaping minds and systems: logs, consent, review, and the right to say no.


## Part 0 Checks: All Vs One Missing

### 129. all_safeguards_example_holds

This is an example check with eleven safety checks, all set to true. With every check true, the safeguards pass.

Example: A kitchen passes its safety list when every item on the list is ticked yes.

### 130. safeguards_fail_if_one_missing

This checks eleven cases, each with exactly one of the eleven safety checks set to false. In every case, the whole safeguard set fails.

Example: A group project checklist fails if any single required item, such as permission or a backup copy, is missing.

### 131. no_log_no_review

A log is a written record of a step. If a step was not logged, this rule says it cannot be reviewed.

Example: If no one wrote down what happened in a meeting, there is no record to check later.

### 132. log_allows_review

If a step was logged, this rule says it can be reviewed. The content number does not matter in this check.

Example: A saved receipt can be looked at again if a price is questioned.

### 133. review_is_log

For any step, “can review” gives exactly the same yes or no as “was logged.” It is a direct copy rule.

Example: A photo can be shown later exactly when it was saved in the first place.

### 134. reversible_allows_full_scale

“Reversible” means a change can be undone. A reversible change is allowed at full scale in this rule, even at size 100.

Example: Rearranging chairs for an event is fine at full size because they can be moved back.

### 135. irreversible_blocks_full_scale

A change that cannot be undone is not allowed at full scale in this rule. The size, 100, does not override that block.

Example: Painting every wall bright red without permission is blocked because it is hard to undo.

### 136. small_trial_always_allowed

This rule always allows a small trial, for any change. It does not check whether the change can be undone.

Example: Tasting one spoonful of a new soup is allowed before serving a whole pot.

### 137. full_scale_requires_reversible

For any change, “can try at full scale” gives exactly the same yes or no as “is reversible.” Full scale depends only on being able to undo it.

Example: A phone app update can go to everyone only if it can be rolled back when needed.

### 138. no_consent_no_proceed

Consent means the affected people agreed. If a group of 10 did not consent, this rule says you cannot proceed with that group.

Example: You cannot use a friend’s photo in a poster if they said no.

### 139. consent_allows_proceed

If a group of 10 did consent, this rule says you can proceed with that group. The group size does not change the result here.

Example: A class photo can be shared when everyone in it agreed.

### 140. proceed_is_consent

For any affected group, “can proceed” gives exactly the same yes or no as “the group consented.” It is a direct copy rule.

Example: Borrowing a neighbour’s ladder is allowed exactly when the neighbour said yes.

### 141. revise_formation_holds

Revising a formation setup here means replacing it with all eleven safety checks set to true. After that revision, the safeguards pass.

Example: Fixing every item on a safety checklist makes the checklist pass.

### 142. revise_is_idempotent

Revising a formation setup twice gives the same result as revising it once, because the revision always sets all checks to true. “Idempotent” means the second try changes nothing more.

Example: Ticking every box on a form again leaves the same fully ticked form.

### 143. refusing_to_revise_keeps_failure

This is a simple logic check: if the safeguards fail, then they fail. Changing nothing leaves the failure as it was.

Example: A leaking tap keeps leaking until someone repairs it.

### 144. formation_must_revise_when_error

If the safeguards were failing, revising the setup still makes them pass, because revision sets all checks to true. The earlier failure does not block the fix in this model.

Example: A failed bike safety check can pass after every fault on the list is fixed.

### 145. builder_cannot_say_no

In this rule, the builder — the person or team who made the thing — is not counted as a reviewer who can say no. Review must come from someone else.

Example: A student marking their own exam does not count as an independent check.

### 146. independent_can_say_no

An independent reviewer, meaning someone not involved in building it, can say no in this rule.

Example: A referee who is not on either team can stop a match for a foul.

### 147. external_can_say_no

An external reviewer, meaning someone from outside, can also say no in this rule.

Example: A health inspector from outside a restaurant can close its kitchen if it is unsafe.

### 148. builder_is_not_independent

This small rule check says the person who built something does not count as an independent reviewer, meaning a separate checker. The builder is marked "not independent."

Example: A student who wrote an essay cannot also be the outside teacher who grades it.

### 149. independent_is_independent

This small rule check says a reviewer labeled "Independent" does count as independent. It only checks the label in the rules, not whether a real person is truly fair.

Example: A referee who plays for neither team counts as a separate referee.

### 150. unlimited_stimulus_unsafe

A stimulus is something that pushes or excites a system, like a loud alert. This check says a strong stimulus with no limit is marked unsafe, whatever its strength number is.

Example: A phone that buzzes nonstop with no mute button is not safe to leave on.

### 151. limited_stimulus_safe

This check says the same strong stimulus is marked safe when it has a limit. The rule only looks at whether a limit is present, not at how strong it is.

Example: A kitchen timer that beeps loudly but stops after one minute has a clear limit.

### 152. memory_without_source_no_provenance

Provenance means a record of where something came from. This check says a memory note with no source named has no provenance, even if it lists some evidence.

Example: A note saying "someone told me" with no name does not show where it came from.

### 153. memory_without_evidence_no_provenance

This check says a memory note that names a source but has zero evidence still has no provenance. Both a source and at least some evidence are needed.

Example: Saying "the weather app said so" but showing no forecast is not enough proof.

### 154. memory_with_both_has_provenance

This check says a memory note with a named source and at least one piece of evidence does count as having provenance. It does not check whether the evidence is good.

Example: A receipt that names the shop and shows one item proves where the purchase came from.

### 155. unchecked_reward_unsafe

This small rule check says a reward with no check on it is marked unsafe, even though the amount is large. The rule only looks at whether it was checked.

Example: Giving out prize money with nobody counting it first is not a safe setup.

### 156. checked_reward_safe

This check says the same reward is marked safe when it has been checked. It does not judge whether the amount itself is wise.

Example: Prize money that two people counted and signed for has passed a basic check.

### 157. reach_limited_when_all_limited

Reach means how far a system can act. This check says reach counts as limited when the system itself, its tools, and the institution behind it are all limited.

Example: A school club is kept small when its members, its budget, and its room booking are all capped.

### 158. reach_not_limited_when_tool_unlimited

This check says reach does not count as limited if the tools are unlimited, even when everything else is limited. One open door is enough to fail this test.

Example: A child with a screen-time limit but an unlimited games console is not really limited.

### 159. reach_not_limited_when_institution_unlimited

This check says reach does not count as limited if the institution, meaning the larger organization behind it, is unlimited. The other limits do not make up for that.

Example: A small local team backed by a huge company with no spending cap is not truly small.

### 160. reach_is_limited_def

This states the exact rule for limited reach: the system, its tools, and its institution must all be limited at the same time. If any one is not limited, the answer is no.

Example: A bike is only locked up if the frame lock, wheel lock, and shed lock are all on.

### 161. canExpand_iff_safeguardsHold

Safeguards are safety checks that must all pass. This rule says a system may expand, meaning grow or do more, exactly when all its safeguards hold, and not otherwise.

Example: A food stall may open a second counter only when every hygiene check passes.

### 162. mustPause_is_not_safeguardsHold

This rule says "must pause" is exactly the opposite of "all safeguards hold." If the safeguards do not all hold, the system must pause.

Example: If any traffic light on a crossing is broken, cars must stop rather than go.

### 163. mustPause_when_not_hold

This check says that if the safeguards fail, the system must pause. It is a direct use of the pause rule, not a new finding.

Example: If a ladder has a cracked step, you stop climbing and fix it first.

### 164. canExpand_when_hold

This check says that if all safeguards hold, the system is allowed to expand. It does not say expanding is a good idea, only that the rule permits it.

Example: When every item on a pilot's checklist passes, the plane is cleared to take off.

### 165. formation_may_proceed_iff_hold

This rule says a formation, meaning a setup being built, may go ahead exactly when all safeguards hold. It is the same all-or-nothing safety test under another name.

Example: A school trip may go ahead only when permission slips, buses, and teachers are all sorted.


# Part 4 — The Bridges

Small links that connect the parts above, so they work as one system.

### 166. bridge1_unknown_is_pending

This links two parts of the rules: when the evidence gathered is above zero but below the needed amount, one part calls it "partial" and the other also calls the observer's view partial. In plain words, not enough evidence yet means the answer is still pending, meaning not decided.

Example: Seeing two dark clouds is not yet enough to say for sure that it will rain.

### 167. bridge2_release_maps_to_revise

This bundles three rule checks together: an unknown result leads to "release," meaning let go rather than grab; rewriting a description to match reality makes it match; and resetting a setup to all safeguards on makes the safeguards pass. It does not prove these are the same act in real life.

Example: Letting go of a wrong guess, correcting your notes, and restarting with a full checklist are three separate helpful moves.

### 168. bridge3_unknown_to_pause

This bundles three checks: an unknown result leads to release, releasing during friction returns the state to neutral, meaning calm and unstuck, and failed safeguards mean the system must pause.

Example: If you cannot read a road sign, you slow down, stay calm, and stop until you can check.

### 169. bridge4_decode_plus_act_is_agency

This bundles two checks: following the decoding rule, meaning working out what a signal means before acting, ends in a neutral state, and acting is allowed when both submitting to the check and revising are done. Agency here just means being able to act under those two conditions.

Example: A cook who reads the recipe and fixes a mistake before serving is acting with care.

### 170. bridge5_threshold_unifies

A threshold is a cutoff number. This says that when evidence reaches the cutoff, one part calls it "known" and the other says the view is no longer partial, and that the fixed cutoff numbers used elsewhere are just examples of this general rule.

Example: Once you have seen five clear sunny mornings, you have enough to call the week sunny.

### 171. bridge6_no_provenance_is_unknown

This bundles three checks: a claim with no source has no provenance, decoding with no evidence gives "unknown," and a memory with no source has no provenance. In short, no source means no solid decision.

Example: A rumor with no name and no proof stays in the "unknown" pile.

### 172. bridge7_grab_is_refusing_to_revise

This bundles three things: grabbing during friction leads to a trapped state, plus two facts that were assumed at the start, that an error was found and that safeguards failed. It does not prove grabbing and refusing to fix a mistake are the same thing; it only lists them together.

Example: Holding tight to a wrong answer while the teacher's corrections sit unread leaves you stuck.

### 173. bridge8_fake_landing_is_no_fix

This bundles three things: a false claim repeated three times counts as a fake landing, meaning it feels true but is not, plus two assumed facts, that the description does not match reality and safeguards failed. It does not prove the fake feeling caused the lack of a fix.

Example: Hearing an advert many times can make a product feel proven when nothing has been tested.

### 174. bridge9_safeguardsHold_implies_neutral

This bundles three checks: when safeguards hold, expanding is allowed and pausing is not required, and the basic loop always ends in a neutral state anyway. The neutral ending does not depend on the safeguards in this rule.

Example: A washing machine finishing its cycle and a safety checklist passing are two separate good signs.

### 175. bridge10_unified_loop

This bundles four checks: the basic loop ends neutral, following the decoding rule ends neutral, one correcting step makes the description match reality, and resetting a setup makes its safeguards pass. It shows the pieces fit in one list, not that they are one single process in real life.

Example: Checking the map, following the signs, fixing a wrong turn, and refueling are four steps on one trip.


# Part 5 — One Decision Rule

All the rules joined into one decision: go, pause, or stop.

### 176. matchesBool_true_iff

This says the yes-or-no match test says "yes" exactly when the description truly matches reality in both kind and number. The two ways of saying "match" agree.

Example: A label saying "2 liters" matches the bottle only if it really is a 2-liter bottle.

### 177. matchesBool_false_iff

This says the yes-or-no match test says "no" exactly when the description does not match reality. It is the flip side of the previous check.

Example: A label saying "2 liters" on a 1-liter bottle fails the match test.


## Core — 6 Theorems: Unifieddecide Behaves

### 178. unified_neutral_when_all_good

The combined decision rule gives a neutral, calm result when the signal decodes as well-placed, all safeguards hold, and the description matches reality. All three good conditions are needed here.

Example: A green light, a working car, and a clear road together mean you may drive on calmly.

### 179. unified_neutral_when_inverse_follow

The combined rule also gives a neutral result when the signal decodes as inverse, meaning the opposite kind, as long as you follow the decoding rule, safeguards hold, and the description matches. Following the rule means letting go instead of grabbing.

Example: If a sign says the bridge is closed, calmly taking the detour keeps you unstuck.

### 180. unified_pause_when_safeguards_fail

When following the decoding rule, the combined rule says pause if the safeguards fail, whatever the signal and description are. Failed safety checks stop the process.

Example: Even with a perfect recipe, you pause cooking if the smoke alarm battery is dead.

### 181. unified_pause_when_unknown

When following the decoding rule and safeguards hold, an unknown signal still makes the combined rule say pause. Not knowing is enough reason to wait.

Example: If you cannot tell whether milk is still fresh, you wait and check the date first.

### 182. unified_pause_when_mismatch

When the signal looks well-placed and safeguards hold, but the description does not match reality, the combined rule says pause. A wrong description blocks going ahead.

Example: A parcel label with the wrong house number means delivery pauses until it is fixed.

### 183. unified_trapped_on_override_unknown

If someone overrides the rule and grabs anyway while the signal is unknown, the combined rule gives a trapped state. This holds no matter what the safeguards or description say.

Example: Grabbing a hot pan without checking if it is hot gets your hand stuck with a burn.

### 184. unified_trapped_on_override_inverse

If someone overrides the rule and grabs anyway when the signal is inverse, meaning the opposite kind, the combined rule gives a trapped state. Forcing it against the signal leads to being stuck.

Example: Pushing a door marked "pull" harder and harder just leaves you stuck in the doorway.

### 185. neg1_grab_mimicked_still_traps

This is a concrete test case: a copied or mimicked desire, meaning wanting something only because others do, decodes as unknown, so overriding and grabbing leads to trapped even with all safeguards on and a matching description.

Example: Buying shoes only because a celebrity wore them, then forcing the purchase, leaves you with shoes you never wanted.

### 186. neg2_override_unknown_traps_even_with_safeguards_false

This test case says grabbing anyway on an unknown signal still leads to trapped, even when a safeguard has also failed. The trap result comes before the pause result in the rules.

Example: Running a red light in a car with broken brakes is worse than just needing to stop.

### 187. neg3_override_inverse_still_traps

This test case uses a behavior of grabbing during friction, which decodes as inverse, and shows that overriding and grabbing leads to trapped even with all safeguards on.

Example: Snatching the last slice during an argument, against every signal to share, starts a bigger fight.

### 188. neg4_mismatch_blocks_placed

This test case shows a well-placed desire still only gets a pause when the description's number does not match reality. The mismatch alone blocks a calm go-ahead.

Example: Wanting the right medicine but reading the dose as 2 instead of 1 means you must stop and recheck.

### 189. neg5_fake_landing_does_not_fix

This bundles two checks: a false claim repeated three times is a fake landing, and a mimicked desire followed calmly still gets a pause because it decodes as unknown. Feeling sure does not fix the unknown.

Example: Repeating "this shortcut is faster" does not make an untested route safe to take.

### 190. neg6_refusing_revise_keeps_pause

This bundles two checks: a setup with the first safeguard off fails the safeguards test, and the combined rule then says pause even for a well-placed desire with a matching description.

Example: A team that refuses to fix its broken safety checklist stays benched, however good its players are.

### 191. neg7_safeguards_false_blocks_placed

This test case shows a well-placed desire with a matching description still gets a pause when a safeguard is off. One failed safety check is enough to block it.

Example: A great picnic plan still pauses if nobody checked the weather warning.

### 192. neg8_unknown_blocks_even_with_match

This test case shows a mimicked desire, which decodes as unknown, gets a pause even when safeguards hold and the description matches. The unknown signal alone blocks it.

Example: A neatly filled form still waits if nobody knows whether the event is actually happening.

### 193. neg9_override_inverse_with_safeguards_false_still_traps

This test case shows grabbing anyway on an inverse signal leads to trapped even when a safeguard is off and the description does not match. The trap result wins over the pause result.

Example: Forcing your way through a closed gate with a broken lock gets you caught, not just delayed.

### 194. neg10_release_on_unknown_never_traps

This test case shows that following the decoding rule on an unknown signal does not lead to trapped. In fact, the result in this case is a pause.

Example: Waiting at an unclear crossing keeps you safe instead of stuck in traffic.


## Walkthroughs — 3 Real Inputs, Same Function

### 195. walkthrough_cupid

This walkthrough runs one example both ways: a mimicked desire followed calmly gives a pause, while overriding and grabbing gives trapped. The same input leads to different results depending on the choice.

Example: Wanting a gift only because friends got one: waiting is fine, but grabbing it on credit leaves you stuck with debt.

### 196. walkthrough_predator

This walkthrough runs another example both ways: grabbing during friction decodes as inverse, so following the rule and letting go gives a neutral result, while overriding and grabbing gives trapped.

Example: In a heated chat, letting go of the last word calms things down, but forcing a reply keeps the fight going.

### 197. walkthrough_karma

This is one fixed test of the decision rule: when you follow the reading of a "placed" desire, all safety checks pass, and your picture matches the facts (1 = 1), the result is Neutral, meaning calm and okay; if your picture is wrong (2 instead of 1), the result is Pause, meaning stop and wait.

Example: A recipe says 1 cup of flour and you measured 1 cup, so you cook; if you measured 2 cups, you stop and check.


## Revise Fixes — After Revise, Pause Becomes Neutral

### 198. unified_after_revise_is_neutral

For this one set-up, after you fix your picture to match the facts and fix all the safety checks, following the reading gives Neutral. It is a small check that the "revise" step really does repair those two things.

Example: You correct the address on a parcel and add the missing stamp, so the post office accepts it.


## No Sorry. No New Axioms. Proved From The 198 Only.

### 199. neg11_never_neutral_when_safeguards_false

If even one safety check fails, following the reading can never give Neutral, no matter what the other inputs are. The rule will not say "okay" while a safeguard is missing.

Example: A school trip cannot be approved if the permission slips are missing, even if the bus and driver are ready.

### 200. neg12_never_neutral_when_unknown

If the reading comes back Unknown, meaning it could not be read clearly, following it can never give Neutral, even when all safety checks pass.

Example: A traffic light that is completely dark is not a green light, so you do not just drive through.

### 201. neg13_never_neutral_when_mismatch

If the reading says "placed," the safety checks pass, but your picture does not match the facts, following the reading can never give Neutral.

Example: Your phone says you have enough money, but the bank balance says otherwise, so the payment does not go through as fine.

### 202. neg14_never_neutral_on_override_unknown

If you force your way anyway (OverrideGrab) when the reading is Unknown, the result can never be Neutral, whatever the safety checks or match say.

Example: Grabbing a hot pan without checking if it is hot never counts as a calm, safe move.

### 203. neg15_never_neutral_on_override_inverse

If you force your way anyway when the reading is Inverse, meaning it points the opposite way, the result can never be Neutral.

Example: Pushing a door marked "pull" as hard as you can never counts as opening it the calm way.

### 204. neg16_follow_never_traps

Following the reading, instead of forcing, can never end in Trapped, the stuck bad outcome, for any input at all. This is a general rule check, not a claim about the real world.

Example: Waiting at a red light may delay you, but waiting itself never locks you inside the car.


# Part 6 — Checks on the Whole System

Does the full system behave? These theorems check the checker.

### 205. meta1_total

The decision rule always gives exactly one of its three answers: Neutral, Pause, or Trapped. There is no fourth answer and no missing answer.

Example: A simple form always ends as approved, waiting, or rejected; it never ends blank.

### 206. meta2_follow_never_traps

This repeats theorem 204 in the summary section: following the reading can never end in Trapped, for any input.

Example: Letting go of a tug-of-war rope may end the game, but it does not tie you to the rope.

### 207. meta_helper_inverse_mismatch_pauses

If the reading is Inverse, the safety checks pass, but your picture does not match the facts, then following the reading gives Pause.

Example: The weather app says rain and your window shows sun, so you wait and check again before packing.

### 208. meta3a_neutral_implies_good

If following the reading gives Neutral, then the safety checks must have passed, the reading was not Unknown, and if the reading was "placed" then your picture matched the facts.

Example: If a cake was served as ready, the oven timer must have finished and the recipe must not have been a mystery.

### 209. meta3b_good_implies_neutral

The other way round: if the safety checks pass, your picture matches the facts, and the reading is either "placed" or Inverse, then following the reading gives Neutral.

Example: If your ticket, ID, and boarding time all check out, you are waved through the gate.

### 210. meta3_neutral_iff_all_good

Neutral happens exactly when all three good things hold together: safety checks pass, picture matches facts, and the reading is "placed" or Inverse. If any one is missing, Neutral does not happen.

Example: A bike ride is fine only when the tyres, brakes, and lights all work; one broken part is enough to stop.

### 211. meta4_pause_iff_blocked

Pause happens exactly when something blocks you: a safety check fails, or the reading is Unknown, or your picture does not match the facts.

Example: A shop till pauses the sale if the card fails, the price is unreadable, or the total does not match.

### 212. meta5_override_neutral_implies_placed

If forcing your way somehow still gives Neutral, then the reading must have been "placed"; it cannot have been Unknown or Inverse.

Example: If pushing through a crowd ended calmly, the path must actually have been open, not blocked or backwards.

### 213. meta6_revise_fixes_general

For any case where the reading is "placed," fixing your picture to match the facts and fixing the safety checks makes following the reading give Neutral.

Example: Correcting a student's wrong answer and handing in the missing homework turns a held grade into a pass.

### 214. meta7_decision_determined

Two cases get the same decision if they share the same four things: the mode (follow or force), whether safety checks pass, whether the picture matches, and the reading. Nothing else hidden changes the answer.

Example: Two identical shopping baskets at the same till, with the same payment result, get the same total.


# Part 7 — Evidence, Trust and the Final Locks

Proof of who said what, what counts as evidence, and the last safety locks: conflict first, then required parts, then origin, then limits.


## 1. G1 -- Independent Evidence

### 215. three_copies_one_source_is_partial

Three copies of the same claim from one source count only as Partial evidence, not full proof, because copies are not independent sources. Independent means coming from different places, not just repeated.

Example: Hearing the same rumour from one friend three times is still just one friend's rumour.

### 216. three_distinct_sources_is_known

The same claim from three different sources counts as Known, the rule's top evidence level.

Example: Three separate weather stations all reporting rain is stronger than one station reporting it three times.

### 217. duplicate_does_not_increase

Adding an evidence item whose source is already in the list never changes the evidence level, whatever the target number of sources is.

Example: Adding a second copy of the same receipt to a folder does not make the folder prove more.

### 218. known_requires_distinct

If the evidence level is Known for a given target, then the number of different sources must be at least that target. You cannot reach the top level with too few separate sources.

Example: If a club needs three different signatures, a "complete" form must really have at least three different names.


## 2. G2 -- Attestation

### 219. full_config_holds_attested

A set-up with a valid signed check (an attestation) for all eleven safety items passes the attested safety test at time zero. An attestation is a signed statement by someone that a check was done.

Example: A kitchen passes inspection when all eleven checklist boxes have a proper signature.

### 220. claimant_cannot_attest_own

A signed check is invalid when the person making the claim is also the person signing it off. You cannot approve your own claim.

Example: You cannot mark your own exam and count it as an official grade.

### 221. expired_attestation_invalid

A signed check that ran out at time 10 is invalid when checked at time 50, because it has expired.

Example: An out-of-date bus pass does not work, even if it was real when it was issued.

### 222. revoked_attestation_invalid

A signed check that has been cancelled (revoked) is invalid, even if its dates look fine.

Example: A cancelled bank card is refused, even though the card itself still looks normal.

### 223. valid_attestation_passes

One concrete signed check passes: a different person signed it, it is in date, and it has not been cancelled.

Example: A teacher signs a student's form before the deadline, so the office accepts it.

### 224. attested_empty_fails

A set-up with no signed checks at all fails the attested safety test.

Example: A form with every signature box empty is sent back.

### 225. attested_one_missing_fails

A set-up with only one of the eleven needed signed checks fails the test; one good check is not enough for the whole set.

Example: Wearing a helmet does not make a car safe if the seatbelts and brakes were never checked.

### 226. self_attestation_never_valid

In general, any signed check where the signer and the claimant are the same person is always invalid, at any time.

Example: A shop owner writing "best shop in town" on their own window is not an independent review.


## 3. G3 -- Evidence-Constrained Revision

### 227. revision_requires_known_evidence

Trying to change your picture with only weak evidence (one source, when three are needed) is refused; the change function returns nothing.

Example: One blurry photo is not enough to rewrite the school record.

### 228. revision_requires_independent_verifier

Trying to change your picture is refused when the person making the change and the person checking it are the same, even with strong evidence.

Example: An accountant cannot both move the money and be the only person who audits the move.

### 229. revision_with_evidence_succeeds

With strong evidence from three sources and a different checker, the change to the picture goes through and returns a result.

Example: Three witnesses and a separate judge let the record be corrected.

### 230. rollback_concrete

After that successful change, undoing it (rollback) gives back the old picture exactly.

Example: Pressing undo after editing a document brings back the earlier version.


## 4. G4 -- Contradiction

### 231. two_known_contradictory_is_conflict

Two different sources saying opposite things, "A is true" and "A is false," are flagged as an evidence conflict, with both items kept in the report.

Example: One friend says the shop is open and another says it is closed, so you flag a disagreement instead of guessing.

### 232. same_source_same_claim_is_not_conflict

The same source repeating the same claim is not a conflict.

Example: Your mum telling you twice that dinner is at six is not two opinions fighting.

### 233. distinct_sources_same_claim_is_not_conflict

Two different sources saying the same thing is not a conflict; they agree.

Example: Two clocks both showing noon agree with each other.

### 234. conflict_is_not_pause

The Conflict answer is a different label from Pause. This only checks the labels are not the same thing.

Example: A "disagreement" stamp on a form is not the same stamp as "waiting."

### 235. conflict_is_not_trapped

The Conflict answer is also a different label from Trapped. Again, this is just a label check.

Example: A "disagreement" stamp is not the same stamp as "rejected and stuck."

### 236. merge_preserves_agreement

Merging two identical pictures, both "Physical, 1," produces no conflict marker.

Example: Two shopping lists that both say "milk, 1" combine without any argument.

### 237. merge_marks_disagreement

Merging two pictures that differ, "Physical, 1" and "Physical, 2," produces a conflict marker.

Example: One list says 1 bottle of milk and the other says 2, so the merged list flags the difference.

### 238. attestation_conflict_detected

Two signed checks for the same safety item, signed by different people, but based on opposite claims, are flagged as an attestation conflict.

Example: Two inspectors sign the same kitchen form, but one says the fridge works and the other says it does not.

### 239. revision_conflict_detected

Two change records that end with different new pictures (value 2 versus value 99) are flagged as a revision conflict.

Example: Two editors change the same document to two different final versions, so the system flags a clash.

### 240. revision_no_conflict_when_same

The same change record listed twice is not a revision conflict, because both end at the same picture.

Example: Saving the same photo twice does not create two different photos.

### 241. policy_effect_conflict_detected

If the stated claim is "Physical, 2" but the actual result is "Physical, 1," that mismatch is flagged as a policy-effect conflict, meaning what was promised and what happened do not match.

Example: A shop promises 2 items in the box but only 1 is inside, so you flag the difference.

### 242. policy_effect_no_conflict_when_match

If the stated claim and the actual result both say "Physical, 2," there is no policy-effect conflict.

Example: The box really contains the 2 items the label promised, so there is nothing to flag.


## Meta 3 = Soundness: Neutral Implies All Checks Passed.

### 243. META3_neutral_implies_attested

In the fuller decision rule, if the result is Neutral, then all eleven attested safety checks must have passed. Neutral cannot sneak past missing signed checks.

Example: If a building was opened to the public, all its safety certificates must have been in order.

### 244. META3_neutral_implies_no_conflict

In the fuller decision rule, if the result is Neutral, then there was no conflict among the evidence items.

Example: If a match result was accepted as final, the referees were not reporting opposite scores.

### 245. META3_neutral_implies_no_attestation_conflict

In the fuller decision rule, if the result is Neutral, then there was no conflict among the signed safety checks.

Example: If a trip was approved, the signed permission forms were not contradicting each other.

### 246. META3_neutral_implies_known

If the decision rule gives Neutral, meaning a clear pass, then the evidence must count as Known, meaning it came from at least three different sources. This is one small check on the rule, not proof that the claim itself is true.

Example: If a school form is approved, this says the approval could not have happened without three different people backing it.

### 247. META4_all_good_implies_neutral

If there is no clash in the evidence or in the signed safety checks, all safety checks pass, the evidence is Known from at least three sources, and the current picture matches the claim, then the rule gives Neutral when it follows a Known reading and there is no change record. In short, when every listed check passes, the rule does not block it.

Example: A recipe can go ahead when three cooks agree, the safety checks are signed, and the ingredients match the shopping list.

### 248. META4_revision_good_implies_neutral

A change can still get Neutral if there are no clashes, the safety checks pass, the main evidence is Known, a different person checks the change than the person who made it, the change has enough evidence, it starts from the current picture, and its new picture matches the claim. This checks the good-change path in the rule.

Example: A teacher accepts a corrected answer when another teacher checked it, the notes support it, and it fixes the old answer to the claimed one.

### 249. META7_determinism

Running the same decision rule twice with exactly the same inputs gives exactly the same answer. This is a very basic sameness check.

Example: Pressing the same calculator buttons in the same order gives the same total both times.

### 250. META7_exhaustive

The decision rule always gives one of four answers: Neutral for a clear pass, Pause for wait, Trapped for a bad forced grab, or Conflict for a clash that is flagged. There is no fifth answer hiding in the rule.

Example: A traffic light in this system can only show one of its listed colours, never a surprise new colour.


## 7. Negative Tests N3-1 .. N3-16

### 251. N3_1_copies_are_pause

In this test case, three copies of the same claim from the same source give Pause, meaning wait, even though the other setup looks good. Copies from one source do not count as three different sources.

Example: Hearing the same weather rumour three times from one friend is still only one friend saying it.

### 252. N3_1_copies_not_neutral

This is the same test case as the one before, stated more weakly: three copies from one source do not give Neutral, meaning they do not get a clear pass. It does not by itself say which other answer is given.

Example: Three photocopies of one permission slip are not the same as slips from three different parents.

### 253. N3_2_contradiction_is_conflict

In this test case, sources say both “A is true” and “A is false,” so the rule gives Conflict, meaning it flags a clash in the evidence. It names the clash as an evidence clash and keeps the list of items.

Example: If one friend says the shop is open and another says it is shut, you flag the disagreement instead of picking one.

### 254. N3_2_contradiction_not_neutral

This is the same clashing-evidence test, stated more weakly: it does not give Neutral, meaning it does not get a clear pass. It does not by itself name the exact other answer.

Example: Two opposite reports about rain do not count as a clear “yes, take no umbrella.”

### 255. N3_3_no_attestations_is_pause

In this test case, there are no attestations, meaning no signed safety checks from another person, so the rule gives Pause, meaning wait. Good evidence alone is not enough in this setup.

Example: A school trip form with no adult signatures is put on hold, even if the plan looks fine.

### 256. N3_4_self_attestation_is_pause

In this test case, the only signed safety check is signed by the same person who made the claim, and the other safety checks are missing too, so the rule gives Pause. Signing your own check does not make this setup pass.

Example: Marking your own homework and calling it checked does not count as a teacher check.

### 257. N3_5_expired_is_pause

In this test case, the only signed safety check has expired by the time used, and the other safety checks are missing too, so the rule gives Pause. An out-of-date check does not make this setup pass.

Example: An expired bus pass does not let you ride, even if it worked last month.

### 258. N3_6_revoked_is_pause

In this test case, the only signed safety check has been revoked, meaning cancelled, and the other safety checks are missing too, so the rule gives Pause. A cancelled check does not make this setup pass.

Example: A cancelled gym card will not open the door, even if you still carry it.

### 259. N3_7_revision_without_evidence_is_pause

In this test case, a change record has only weak evidence, meaning too few different sources, so the rule gives Pause. The change is not accepted on that little support.

Example: Changing the class timetable because one person mentioned it, with no other support, gets put on hold.

### 260. N3_8_self_verified_revision_is_pause

In this test case, the person who made a change is also the person who checked it, so the rule gives Pause. A change needs a different checker in this rule.

Example: If you write a price tag and then approve your own price, the shop still waits for someone else to check it.

### 261. N3_9_two_revisions_conflict

Two change records that point to different new values are flagged as a revision conflict, meaning the changes clash with each other. This small test only checks the clash-finder, not the full decision.

Example: Two notes saying “move the meeting to 2” and “move the meeting to 99” cannot both be followed.

### 262. N3_9_last_writer_does_not_win

Swapping the order of those two clashing change records still gives a revision conflict. The last one in the list does not simply win.

Example: Putting the “meet at 99” note on top of the “meet at 2” note does not erase the clash.

### 263. N3_10_two_attestations_conflict

Two signed safety checks of the same kind, from different signers, back opposite claims, so the clash-finder flags an attestation conflict, meaning the signed checks clash. This test only checks that finder.

Example: Two referees sign opposite scores for the same game, so the score sheet is flagged.

### 264. N3_10_attestation_conflict_is_conflict_outcome

When those clashing signed checks are put into the full decision rule, the answer is Conflict, meaning the clash is flagged. Otherwise good evidence does not hide the clash.

Example: Even if the team played well, two opposite signed scores still stop a clear result.

### 265. N3_11_policy_effect_is_conflict_not_unknown

When the claimed plan says one value and the actual effect, meaning what really happened, shows a different value, the finder returns a policy-effect conflict, meaning plan and result clash. It also says the result is not “none found.”

Example: A phone plan promises one price, but the bill shows another, so the mismatch is flagged instead of ignored.

### 266. N3_12_safeguards_false_is_pause

In this test case, the safety checks do not hold because the signed-check list is empty, so the rule gives Pause. This is much the same setup as the earlier no-signed-checks test.

Example: A kitchen with no checked safety list waits before serving food to a big group.

### 267. N3_13_unknown_is_pause

In this test case, the reading is Unknown, meaning the rule cannot tell what it is looking at, and there is no evidence listed, so following that reading gives Pause. Unknown does not get a clear pass.

Example: If a road sign is covered in snow and you cannot read it, you slow down and wait rather than guess.

### 268. N3_14_mismatch_is_pause

In this test case, the current picture has value 1 but the claim says value 2, and there is no change record, so the rule gives Pause. A mismatch does not pass.

Example: If the label says two eggs but the box shows one, you stop and check instead of paying as if all is fine.

### 269. N3_15_override_on_unknown_is_trapped

In this test case, OverrideGrab, meaning forcing a grab anyway, is used when the reading is Unknown, so the answer is Trapped, meaning stuck in the bad forced choice. Forcing it does not turn Unknown into a pass.

Example: Grabbing a mystery box and refusing to put it down leaves you stuck with whatever is inside.

### 270. N3_15_override_on_inverse_is_trapped

In this test case, forcing a grab anyway when the reading is IsInverse, meaning flipped or opposite, gives Trapped. The rule treats forcing a flipped reading the same bad way.

Example: Forcing a plug in the wrong way round does not make it fit; it just jams.

### 271. N3_16_follow_never_traps_on_unknown

In this test case, following an Unknown reading, with no evidence listed, does not give Trapped. Waiting is allowed; the bad stuck answer is for forcing a grab.

Example: If you cannot read a friend’s message, waiting to ask them does not trap you in an argument.

### 272. N3_16_follow_conflict_is_not_trapped

In this test case, following the reading when the evidence clashes does not give Trapped. A clash is handled as a clash, not as a forced grab.

Example: Hearing two opposite weather reports and stopping to check is not the same as stubbornly going out unprepared.

### 273. N3_16_follow_conflict_is_conflict

This is the same clashing-evidence test with the exact answer named: the rule gives Conflict, meaning it flags the evidence clash. It keeps the two clashing items in the answer.

Example: One report says “rain” and another says “no rain,” so the forecast is marked as clashing.

### 274. N3_17_stale_revision_oldRep_mismatch_is_pause

In this test case, a change record says it starts from value 2, but the current picture is still value 1, so the change is stale, meaning out of date, and the rule gives Pause. A change built on the wrong starting point does not pass.

Example: Editing last week’s shopping list when the fridge has already changed can buy the wrong food.

### 275. N3_17_stale_revision_not_neutral

This is the same stale-change test, stated more weakly: it does not give Neutral, meaning it does not get a clear pass. It does not by itself name the exact other answer.

Example: Using an old map does not count as a clear “yes, this is the right road.”


## 8. Positive Tests P3-1 .. P3-3

### 276. P3_1_neutral_with_full_attestation

In this good test case, three different sources agree, all signed safety checks are present, and the picture matches the claim, so the rule gives Neutral. This is the plain “everything listed passes” case.

Example: Three friends confirm the meeting time, the room is booked, and the calendar matches, so the plan goes ahead.

### 277. P3_2_revision_with_evidence_is_neutral

In this good test case, a change from value 1 to value 2 has enough evidence and a different checker, so the rule gives Neutral. The change path can pass when its checks pass.

Example: A corrected phone number is accepted when three people confirm it and someone else checks the edit.

### 278. P3_3_conflict_resolved_by_new_evidence

This test says two things together: three agreeing sources with the good setup give Neutral, and the clash-finder finds no evidence clash in those three items. The statement itself does not show a before-and-after story.

Example: Three agreeing reports about sunshine give a clear plan, and none of the three reports clash with each other.

### 279. FIX1_T1_unknown_with_full_evidence_is_pause

Even with three agreeing sources, all signed safety checks, and a matching picture, an Unknown reading still gives Pause when the rule follows the reading. Full evidence does not turn Unknown into a clear pass.

Example: Even with a full shopping basket, if you cannot read the recipe step, you wait instead of guessing.

### 280. FIX1_T4_override_unknown_with_conflict_is_conflict

If someone forces a grab on an Unknown reading but the evidence already clashes, the rule gives Conflict first, not Trapped. The clash is flagged before the forced-grab answer.

Example: If two people shout opposite directions, you flag the clash before blaming the driver for forcing a turn.

### 281. FIX1_T7_override_inverse_with_conflict_is_conflict

If someone forces a grab on a flipped reading but the evidence already clashes, the rule gives Conflict first, not Trapped. Again, the clash wins over the forced-grab answer.

Example: A plug may be the wrong way round, but if the labels also clash, the label clash is flagged first.

### 282. T_D5_1_future_attestation_is_invalid

A signed safety check that starts at time 100 is not valid at time 0. A check cannot count before its start time.

Example: A ticket for next week does not let you into today’s film.

### 283. T_D5_2_attestation_valid_at_start_time

That same signed safety check is valid at time 100, its start time, because it has not expired, has not been cancelled, and was signed by another person. The start moment itself counts.

Example: A ticket for the 7 o’clock film starts working at 7, not only after 7.

### 284. T_D3_1_v2_revision_conflict_is_conflict

In the newer version of the rule, two change records pointing to different new values make the full answer Conflict, even when the rest of the setup looks good. The newer rule can see a list of changes, not just one.

Example: Two editors change a poster to different dates, so the poster is flagged instead of printed.

### 285. T_D3_2_v2_policy_effect_conflict_is_conflict

In the newer version of the rule, when the claimed plan says value 2 but the actual effect shows value 1, the full answer is Conflict. Plan and result clashing is enough to flag it.

Example: A work plan promises delivery on day 2, but the parcel arrives on day 1, so the mismatch is flagged.

### 286. T_D3_3_v2_no_extra_conflict_is_neutral

In the newer version of the rule, when there are no extra clashes and the rest of the setup is good, the answer is Neutral. This control test shows the newer rule does not flag everything.

Example: When the plan, the bill, and the delivery all match, the order goes through normally.

### 287. T_L1_1_alias_collapses_to_two

If two of the three sources really belong to the same organisation, meaning the same group behind different names, they count as one group, so there are only two different groups and the evidence is only Partial, meaning not enough. Different names do not create extra independence.

Example: Two reviews from the same shop under different names are still reviews from one shop.

### 288. T_L1_2_revoked_excluded

If one of the three sources has been revoked, meaning cancelled or banned from counting, only two sources count and the evidence is only Partial. A cancelled source does not help reach three.

Example: If one referee is removed from a match, their vote no longer counts toward the total.

### 289. T_L1_3_v3_with_alias_is_pause

In the group-aware version of the rule, the alias case, where two sources are really one group, gives Pause even though the rest looks good. Counting groups instead of names can stop a pass.

Example: A school vote waits when two “different” clubs turn out to be run by the same club.

### 290. T_L1_4_v3_no_alias_is_neutral

In the group-aware version of the rule, with an empty registry, meaning no aliases or cancelled sources listed, the good setup still gives Neutral. This control test shows the group check does not block a normal good case.

Example: When three truly separate friends confirm a plan, the plan still goes ahead.

### 291. T_L2_1_weak_threshold_fails

In the stricter change rule, one evidence item fails even if the sender asks for a threshold, meaning a minimum count, of only one. The rule always uses its fixed minimum of three different groups, so the change is rejected.

Example: A student cannot lower the pass mark to one question just by writing “pass mark: 1” on the test.

### 292. T_L2_2_fixed_threshold_passes

In the stricter change rule, strong evidence from three sources, aimed at the right claim, with a different checker from a different group, passes and returns the new matching picture plus a change record. This is the good control case.

Example: A corrected address is accepted when three separate people confirm it and an outside checker approves it.

### 293. T_L2_3_target_mismatch_fails

In the stricter change rule, strong evidence still fails if it is aimed at the wrong target, meaning it supports value 99 while the claim is value 2. Good evidence for the wrong change does not count.

Example: Three people confirming a different phone number do not prove the number you claimed.

### 294. T_L2_4_same_org_verifier_fails

In the stricter change rule, a checker with a different ID number still fails if they belong to the same organisation as the person who made the change. Being a different person is not enough if it is the same group.

Example: A shop worker cannot have a co-worker from the same shop act as the outside checker for their own refund.

### 295. T_L2_5_revoked_verifier_fails

This small rule check says a change is refused when the checker, Bob, has been removed from the trusted list. Strong proof does not help if the checker is no longer trusted.

Example: A referee who lost his licence cannot approve a school match, even if the score sheet looks perfect.

### 296. T_L3_1_general_b_and_c_conflict

The clash finder works for any label, not just one fixed label. “B is true” against “B is false” clashes, and so does “C is true” against “C is false.”

Example: One weather app says rain today and another says no rain today, so the system flags a clash.

### 297. T_L3_2_same_polarity_no_conflict

Two reports that say the same thing do not clash, even if they come from different sources. Here both say “B is true,” so no clash is found.

Example: Two friends both say the shop opens at nine, so there is nothing to argue about.

### 298. T_L3_3_a_pair_still_works

The newer, more general clash finder still catches the old test case. “A is true” against “A is false” is still flagged as a clash.

Example: After updating a phone app, it still finds the old saved contact it found before.

### 299. T_L3_4_v3_general_catches_b_pair

With the same reports, the newer decision rule flags the B clash, while the older rule misses it and says all is calm. This only compares two versions of the rule.

Example: A new spell-checker catches a mistake that the old one let through in a school essay.

### 300. T_A1_1_unknown_plus_conflict_is_conflict

When the reading is unknown, meaning unclear, but the reports also clash, the answer is Conflict, meaning “reports clash.” The clash is reported first, instead of just waiting.

Example: You do not know if the road is open, and two drivers give opposite reports, so you flag the clash first.

### 301. T_A1_2_overridegrab_unknown_plus_conflict_is_conflict

OverrideGrab means forcing a grab anyway, and here the reading is also unclear and the reports clash. The answer is still Conflict, not Trapped, meaning stuck, because the clash comes first.

Example: Someone tries to grab the last cake while two people argue over who ordered it, so the argument is flagged first.

### 302. T_A1_3_overridegrab_unknown_no_conflict_is_trapped

If someone forces a grab while the reading is unclear, and there is no clash in the reports, the answer is Trapped, meaning stuck in a bad move. This is the matching control case for the one before it.

Example: Grabbing a tool in a dark shed without knowing what it is can leave you stuck.

### 303. T_A1_4_three_ids_one_org_is_pause

Three report IDs do not count as three separate sources if they all belong to one group. With only one group behind them, the answer is Pause, meaning wait for more proof.

Example: Three notes from the same kitchen team are still just one team saying the soup is ready.

### 304. T_A1_5_bpair_overridegrab_is_conflict

Even when the reading is known and someone forces a grab, clashing B reports still win. The answer is Conflict, not Trapped.

Example: Even if you know the bus time, two timetables that disagree still need sorting out first.

### 305. T_A1_6_no_conflict_all_good_is_neutral

This is a control check: with no clash and everything else good, the answer is Neutral, meaning calm and all clear. The rule does not raise a false alarm.

Example: If all three thermometers agree the room is warm, nobody needs to pause or argue.

### 306. T_A2_1_structured_bool_same_scope_time_is_conflict

Two neat yes-or-no claims clash when they cover the same place and same time but say opposite things. One says the policy is true and the other says it is false, so the answer is Conflict.

Example: Two signs on the same classroom door say “class today” and “no class today” for the same hour.

### 307. T_A2_2_structured_bool_diff_scope_is_neutral

The same opposite claims do not clash if they cover different places or areas. With everything else good, the answer is Neutral, meaning all clear.

Example: “It is raining in Amsterdam” and “it is not raining in Berlin” can both be true.

### 308. T_A2_3_structured_bool_nonoverlap_time_is_neutral

Opposite claims do not clash if their times do not overlap. With everything else good, the answer is Neutral.

Example: The pool is open in the morning and closed in the evening, so both signs can be right.

### 309. T_A2_4_structured_numeric_gt_lt_is_conflict

Number claims can clash too: “more than 10” and “less than 5” cannot both be true for the same thing. The answer is Conflict.

Example: One receipt says you spent over 10 euros and another says under 5 euros for the same lunch.

### 310. T_A2_5_structured_numeric_gt_gt_is_neutral

“More than 10” and “more than 5” can both be true at once, so they do not clash. With everything else good, the answer is Neutral.

Example: Saying a bag weighs over 10 kilos and over 5 kilos is fine, because 12 kilos fits both.

### 311. T_A2_6_structured_multiletter_ab_is_conflict

The neat claim system can handle longer names, not just single letters. “AB is true” against “AB is false” is flagged as Conflict.

Example: A library system can tell that “Harry Potter is available” and “Harry Potter is not available” clash.

### 312. T_A2_7_structured_empty_plus_string_bpair_is_conflict

Even with no neat claims added, the older written B reports still clash on their own. The answer is Conflict, so the old check still works inside the new one.

Example: Even with no new notes on the fridge, the two old notes that disagree still cause a problem.

### 313. T_A2_8_structured_conflict_beats_overridegrab_unknown

A clash in the neat claims wins over forcing a grab with an unclear reading. The answer is Conflict, not Trapped.

Example: If two work rotas clash, that clash is sorted before blaming someone for grabbing a shift.

### 314. T_A3_1_unknown_full_evidence_full_safeguards_is_pause

Even with strong proof and all safety checks passed, an unclear reading still gives Pause, meaning wait. It does not give the all-clear.

Example: A pilot with a good plane still waits if the runway signal is unclear.

### 315. T_A3_2_unknown_plus_evidence_conflict_is_conflict

An unclear reading plus clashing reports gives Conflict, not just Pause. The clash is the more important warning.

Example: If the traffic light is broken and drivers disagree about who goes first, the disagreement is flagged first.

### 316. T_A3_3_overridegrab_unknown_plus_conflict_is_conflict

Forcing a grab, an unclear reading, and clashing reports together still give Conflict. The clash wins over the stuck result.

Example: Grabbing for a phone while two people argue over whose it is means the argument comes first.

### 317. T_A3_4_isinverse_plus_policy_conflict_is_conflict

IsInverse means the reading points the opposite way, and here the promised result also clashes with the real result. The answer is Conflict, not Pause.

Example: A shop promises a refund but gives a bill instead, so the promise and the result clash.

### 318. T_A3_5_three_orgs_one_revoked_is_pause

If one of three source groups is removed from trust, only two trusted groups are left. That is not enough, so the answer is Pause.

Example: If one of three judges is disqualified, the contest waits for another judge.

### 319. T_A3_6_future_attestation_is_pause

An attestation is a signed statement that a safety check was done. If that statement is dated in the future, it does not count yet, so the answer is Pause.

Example: A ticket that only starts tomorrow cannot get you on today’s train.

### 320. T_A3_7_revoked_attestation_is_pause

If a signed safety statement has been cancelled, the safety checks no longer pass. With everything else good, the answer is still Pause.

Example: A cancelled health certificate means a kitchen must wait before opening.

### 321. T_A3_8_revision_target_mismatch_is_pause

A revision is a recorded change from an old value to a new one. If the change record does not match the value it claims to replace, the answer is Pause.

Example: An edit that says it fixes page 5 does not count if you are holding page 9.

### 322. T_A3_9_revision_list_conflict_is_conflict

Two change records that lead to different new values clash with each other. The answer is Conflict, even when everything else is good.

Example: Two editors change the same meeting time to 2 p.m. and 4 p.m., so the clash must be sorted.

### 323. T_A3_10_structured_conflict_plus_overridegrab_is_conflict

A clash in the neat claims plus forcing a grab gives Conflict, not Trapped. The clash is reported first.

Example: Two clashing price tags are flagged before anyone grabs the item and pays.

### 324. T_A3_11_revision_plus_attestation_conflict_is_conflict

Here a weak change record would only cause a wait, but signed safety statements also clash. The clash wins, so the answer is Conflict, not Pause.

Example: A weak excuse for being late matters less than two teachers giving opposite reports about it.

### 325. T_A3_12_no_conflict_all_good_is_neutral

This is a control check: no clash and everything good gives Neutral, meaning all clear. The rule does not raise a false alarm.

Example: If the weather, the map, and your friends all agree on the picnic plan, you can go ahead calmly.

### 326. T_A4_1_good_provenance_good_bound_is_neutral

Provenance means where something came from and who signed for it. With good origin records, a correctly linked safety statement, and everything else good, the answer is Neutral.

Example: A parcel with a clear sender, a real signature, and the right address can be accepted calmly.

### 327. T_A4_2_no_auth_provenance_is_pause

If the origin record has no proof of who signed it, it does not count. The answer is Pause, even if the linked safety statement is good.

Example: An unsigned permission slip from school is not accepted, even if the trip plan looks fine.

### 328. T_A4_3_empty_hash_provenance_is_pause

A hash is a short code that acts like a fingerprint for a record. If that code is empty, the origin record fails and the answer is Pause.

Example: A bank card with a blank number cannot be used, even if your name is on it.

### 329. T_A4_4_bound_kind_mismatch_is_pause

A bound safety statement must match the kind of check it is linked to. Here it is linked to the wrong kind, so the answer is Pause.

Example: A swimming certificate does not prove you passed a driving test.

### 330. T_A4_5_bound_claim_mismatch_is_pause

A bound safety statement must also match the exact claim it is linked to. Here the claim does not match, so the answer is Pause.

Example: A note saying “the cat is fed” does not prove “the dog is fed.”

### 331. T_A4_6_registry_change_new_decision_uses_new_registry

A registry is the trusted-source list. The same case gives Neutral with the old list, but Pause after one source is removed from the list, so new decisions use the new list.

Example: A club member who was allowed in last week may be stopped today if the member list changed.

### 332. T_A5_1_good_v2_revision_is_neutral

A good newer-style change record, with strong proof and a trusted checker, passes inside the full decision rule. With everything else good, the answer is Neutral.

Example: A corrected homework answer with three clear sources and a teacher’s check is accepted.

### 333. T_A5_2_weak_v2_revision_is_pause

A newer-style change backed by only one report is too weak, because three separate sources are needed. The answer is Pause.

Example: One person saying the bridge is safe is not enough when three checks are required.

### 334. T_A5_3_revoked_verifier_v2_is_pause

If the checker for a newer-style change has been removed from trust, the change fails inside the full decision rule. The answer is Pause.

Example: A driving test signed by a banned examiner does not count.

### 335. T_A5_4_same_org_verifier_v2_is_pause

The checker must come from a different group than the person making the change. Here both are from the same group, so the answer is Pause.

Example: A team cannot fairly referee its own football match.

### 336. T_A5_5_revoked_revision_is_pause

If a change record is on the cancelled list, it fails even if it otherwise looks good. The answer is Pause.

Example: A cancelled train ticket does not work, even if the printed time is correct.

### 337. T_A5_6_history_conflict_and_appeal

This checks two cases: past change records that lead to different values give Conflict, and a valid appeal, meaning a formal complaint by a third person, gives Pause. Both stop a calm all-clear, in different ways.

Example: Two different final scores cause a clash, while a fair complaint about one score makes everyone wait.

### 338. T_A6_1_wrapper_good_revision_is_neutral

The wrapper is just a short name for the full decision rule. Through that short name, a good change still gives Neutral, meaning all clear.

Example: Calling the kitchen by a nickname does not change whether dinner is ready.

### 339. T_A6_2_wrapper_bad_provenance_is_pause

Through the short name for the full rule, a bad origin record still gives Pause. The short name does not hide the problem.

Example: Using a shortcut button on a phone still fails if the password is wrong.

### 340. T_A6_3_wrapper_history_conflict_is_conflict

Through the short name for the full rule, clashing past change records still give Conflict. The result is the same as using the long name.

Example: Opening the same map through a shortcut still shows the two roads that disagree.

### 341. T_A6_4_chain_agrees_on_good_inputs

Three layers of the rule, the origin layer, the neat-claim layer, and the change layer, all agree on a good case. Each one gives Neutral.

Example: The cook, the waiter, and the manager all agree the order is correct.

### 342. T_A6_5_conversion_preserves_fields

Changing a newer-style change record into the older style keeps the old value, new value, note, proof, time, maker, and checker. Only the extra target field is dropped.

Example: Copying a contact into an older phone keeps the name and number, but drops one extra note.

### 343. T_A6_6_locked_shas_are_distinct

A SHA is a long fingerprint code for a saved file version. This only checks that the saved codes for versions A5, A4, and A3 are not the same as each other.

Example: Three saved photos having different file codes shows they are not exact copies.

### 344. T_A61_1_bad_provenance_plus_evidence_conflict_is_conflict

This small decision-rule check says: if the origin record (where something came from, and who vouches for it) has no proof attached, but the evidence items also disagree with each other, the system reports Conflict (a clash), not just Pause (wait). The clash is reported first, so it cannot be hidden by the bad origin record.

Example: A parcel has no sender label, and two notes inside give different addresses — you flag the clashing addresses, not just set the parcel aside.

### 345. T_A61_2_bad_provenance_plus_structured_conflict_is_conflict

This check says: if the origin record has no proof attached, and the formal claims also clash (one says a policy holds, the other says it does not), the result is Conflict, not Pause. A real clash is reported even when the paperwork is also bad.

Example: A school form is unsigned, and it also ticks both "yes" and "no" for the same trip — the teacher flags the contradiction first.

### 346. T_A61_3_bad_bound_plus_revision_v2_conflict_is_conflict

This check says: if a signed safety note is tied to the wrong kind of safeguard, and there are also two clashing updated versions of a record, the result is Conflict, not Pause. The clash between versions wins over the faulty note.

Example: A recipe card is filed under "desserts" by mistake, and two newer cards give different oven temperatures — you flag the clashing temperatures first.

### 347. T_A61_4_bad_provenance_plus_revision_v2_conflict_is_conflict

This check says: if the origin record has no proof attached, and two updated versions of a record clash, the result is Conflict, not Pause. Bad paperwork does not hide a clash between versions.

Example: A phone update note has no signature, and two versions of the note promise different release dates — you flag the clashing dates.

### 348. T_A61_5_bad_provenance_plus_policy_conflict_is_conflict

This check says: if the origin record has no proof attached, and there is also a policy clash (the stated rule and its effect do not match), the result is Conflict, not Pause.

Example: A club rule sheet is unsigned and also says both "guests allowed" and "no guests" — you flag the rule clash, not just the missing signature.

### 349. T_A61_6_bad_bound_plus_policy_conflict_is_conflict

This check says: if a signed safety note is tied to the wrong claim, and there is also a policy clash, the result is Conflict, not Pause. The policy clash is reported first.

Example: A weather warning is attached to the wrong town, and the forecast itself says both rain and no rain — you flag the clashing forecast.

### 350. T_A61_7_bad_provenance_plus_attestation_conflict_is_conflict

This check says: if the origin record has no proof attached, and two signed statements (attestations) disagree — one says a claim is true, the other says it is false — the result is Conflict, not Pause.

Example: A delivery slip is unsigned, and two drivers signed opposite notes about whether the box arrived — you flag the disagreement.

### 351. T_A61_8_bad_provenance_plus_revision_v1_conflict_is_conflict

This check says: if the origin record has no proof attached, and two older-style updated records clash, the result is Conflict, not Pause. This is the same idea as the newer-version check, just with the older record format.

Example: A library book has no checkout stamp, and two old cards list different return dates — you flag the clashing dates.

### 352. T_A61_9_bad_provenance_plus_evidence_conflict_plus_trapped_is_conflict

This check says: even when three problems appear together — a bad origin record, clashing evidence, and a "grabbing" mode on an unknown signal that would normally give Trapped (stuck) — the result is still Conflict. The clash is reported before both Pause and Trapped.

Example: In traffic, a driver with no licence grabs the wheel while two road signs point opposite ways — the clashing signs get flagged first.

### 353. T_A61_10_invalid_revision_no_conflict_is_pause

This check says: if an updated record is too weak to count as valid, and nothing actually clashes, the system gives Pause (wait and do not proceed). A weak update alone does not create a Conflict.

Example: A friend sends a blurry photo of a new meeting time with no clear details — you wait for a clearer message instead of arguing about it.

### 354. T_A61_11_all_valid_no_conflict_is_neutral

This check says: when the evidence, origin record, and signed safety note are all in order and nothing clashes, the result is Neutral (no flag raised). It only means this test case passes the rules, not that the claim itself is true.

Example: A homework page is signed, dated, and consistent — the teacher simply accepts it without any warning.

### 355. T_A61_12_bad_provenance_no_conflict_is_pause

This check says: if the origin record has no proof attached and nothing clashes, the result is Pause. Bad paperwork alone makes the system wait; it does not invent a clash.

Example: A bank form arrives with no signature and no other problem — the bank waits for a signed copy.

### 356. T_A61_13_good_revision_is_neutral

This check says: a good updated record, together with a good origin record and no clash, gives Neutral. A proper update is allowed through without a flag.

Example: A calendar invite is moved to a new time with a clear note from the organiser — everyone just uses the new time.

### 357. T_A61_14_old_pause_new_conflict_same_inputs

This check compares the old and new rules on the exact same inputs: bad origin record plus clashing evidence. The old rule wrongly gave Pause, hiding the clash, while the new rule gives Conflict, which is the fix.

Example: An old smoke alarm only beeped softly for both burnt toast and a real fire; the new one clearly signals fire when there is one.

### 358. T_A62_1_empty_provs_no_conflict_is_pause

This check says: if there is no origin record at all, and nothing clashes, the result is Pause, not Neutral. Missing required paperwork cannot count as "all fine."

Example: A job application with the references section left blank is put on hold, not approved.

### 359. T_A62_2_empty_bounds_no_conflict_is_pause

This check says: if there is no signed safety note at all, and nothing clashes, the result is Pause, not Neutral. A required check that is simply missing does not pass.

Example: A bike with no brake check sticker is held back from the school trip until it is checked.

### 360. T_A62_3_empty_items_no_conflict_is_pause

This check says: if there are no evidence items at all, and nothing clashes, the result is Pause. With zero evidence, the system waits instead of saying all is fine.

Example: A weather app with no readings at all shows "waiting for data," not "sunny."

### 361. T_A62_4_all_empty_no_conflict_is_pause

This check says: if the evidence, origin records, and signed safety notes are all empty, the result is Pause. Completely empty input never counts as a pass.

Example: Handing in a blank exam sheet does not earn a pass; it is simply not accepted.

### 362. T_A62_5_empty_provs_plus_evidence_conflict_is_conflict

This check says: if there is no origin record, but the evidence items clash, the result is Conflict, not Pause. Reporting the clash still comes before waiting for missing paperwork.

Example: Two friends give opposite stories about who broke a window, and neither story is signed — you flag the clash first.

### 363. T_A62_6_empty_bounds_plus_structured_conflict_is_conflict

This check says: if there is no signed safety note, but the formal claims clash (policy true versus policy false), the result is Conflict, not Pause.

Example: A shop has no safety certificate on the wall, and its signs say both "open" and "closed" — you flag the clashing signs first.

### 364. T_A62_7_empty_items_plus_structured_conflict_is_conflict

This check says: even with no evidence items at all, if the formal claims clash, the result is Conflict. The clash is reported with an empty evidence list, because the clash is in the claims themselves.

Example: No photos exist of an event, but two official statements about it say opposite things — the statements still clash.

### 365. T_A62_8_empty_provs_plus_policy_conflict_is_conflict

This check says: if there is no origin record, but there is a policy clash, the result is Conflict, not Pause. The clash wins over the missing paperwork.

Example: A game rulebook has no author page and says a player both may and may not skip a turn — you flag the rule clash.

### 366. T_A62_9_empty_provs_plus_revision_v2_conflict_is_conflict

This check says: if there is no origin record, but two updated versions of a record clash, the result is Conflict, not Pause.

Example: Two versions of a bus timetable show different last buses, and neither says who printed it — you flag the clashing times.

### 367. T_A62_10_all_mandatory_present_no_conflict_is_neutral

This check says: when all required inputs are present — evidence, origin record, and signed safety note — and nothing clashes, the result is Neutral. This confirms the stricter missing-input rule did not break the normal good case.

Example: A parcel with a label, contents list, and signature is delivered without any hold-up.

### 368. T_A62_11_good_revision_is_neutral

This check says: a good updated record with all required inputs present gives Neutral. Proper updates still pass under the stricter rule.

Example: A recipe is updated with a clear note and all ingredients listed — the cook just follows the new version.

### 369. T_A62_12_old_neutral_new_pause_same_inputs

This check compares old and new rules on the same inputs: no origin record, everything else fine. The old rule wrongly gave Neutral, letting missing paperwork pass, while the new rule gives Pause, which is the fix.

Example: An old door lock opened for anyone with no key card at all; the new one stays shut until a card is shown.

### 370. T_A63_1_revoked_bound_no_conflict_is_pause

This check says: if a signed safety note has been revoked (officially cancelled), and nothing clashes, the result is Pause. A cancelled note no longer counts, even if its wording matches.

Example: A cancelled concert ticket does not get you in, even though it looks like a real ticket.

### 371. T_A63_2_self_bound_no_conflict_is_pause

This check says: if a signed safety note was signed by the same person who made the claim, and nothing clashes, the result is Pause. You cannot vouch for yourself; someone else must sign.

Example: A student cannot sign their own permission slip for a school trip — a parent must sign it.

### 372. T_A63_3_future_bound_no_conflict_is_pause

This check says: if a signed safety note is dated in the future (time 100 when it is now time 0), and nothing clashes, the result is Pause. A note from the future cannot be trusted yet.

Example: A cheque dated next year cannot be cashed today.

### 373. T_A63_4_expired_bound_no_conflict_is_pause

This check says: if a signed safety note has expired (it ran out at time 10 and it is now time 50), and nothing clashes, the result is Pause. Out-of-date notes do not count.

Example: An expired bus pass does not let you ride, even if it was valid last month.

### 374. T_A63_5_good_bound_no_conflict_is_neutral

This check says: a fully good signed safety note, with no clash, gives Neutral. This confirms the stricter note-checking did not break the normal good case.

Example: A valid, in-date library card lets you borrow the book with no questions.

### 375. T_A63_6_good_bound_good_revision_is_neutral

This check says: a good signed safety note together with a good updated record gives Neutral. Both proper parts pass together.

Example: A phone with a valid warranty and a proper software update keeps working with no warnings.

### 376. T_A63_7_revoked_bound_plus_evidence_conflict_is_conflict

This check says: if a signed safety note is revoked, but the evidence items also clash, the result is Conflict, not Pause. The clash is still reported first.

Example: A cancelled ticket plus two different seat numbers printed for the same show — you flag the clashing seats first.

### 377. T_A63_8_self_bound_plus_structured_conflict_is_conflict

This check says: if a signed safety note was self-signed, but the formal claims also clash, the result is Conflict, not Pause.

Example: A shop owner signs his own hygiene certificate, and his signs say both "fresh daily" and "frozen" — you flag the clashing signs.

### 378. T_A63_9_empty_bounds_no_conflict_is_pause

This check says: under the newer rule, having no signed safety note at all still gives Pause when nothing clashes. The earlier missing-input rule is still in force.

Example: A car with no inspection sticker at all is still held back, just as before.

### 379. T_A63_10_empty_provs_no_conflict_is_pause

This check says: under the newer rule, having no origin record at all still gives Pause when nothing clashes. That earlier rule was kept, not dropped.

Example: A package with no sender information is still held at the post office counter.

### 380. T_A63_11_bad_provenance_no_conflict_is_pause

This check says: an origin record with no proof attached still gives Pause under the newer rule when nothing clashes. The origin check was kept alongside the stricter safety-note check.

Example: An unsigned letter from a bank is still put aside until it can be verified.

### 381. T_A63_12_old_neutral_new_pause_same_inputs

This check compares old and new rules on the same inputs: a revoked signed safety note, everything else fine. The old rule wrongly gave Neutral because it only checked the wording, while the new rule gives Pause, which is the fix.

Example: An old ticket scanner only read the barcode and let cancelled tickets in; the new one checks if the ticket was cancelled.

### 382. T_A64_1_future_provenance_no_conflict_is_pause

This check says: if the origin record and its proof are both dated in the future (time 50 when it is now time 0), and nothing clashes, the result is Pause. Paperwork from the future does not count yet.

Example: A letter postmarked next month cannot prove something was sent today.

### 383. T_A64_2_auth_future_provenance_no_conflict_is_pause

This check says: even if the origin record itself is dated now, if its proof (the signature) is dated in the future, the result is Pause. Both dates are checked, not just one.

Example: A form filled in today but signed with next week's date is put on hold.

### 384. T_A64_3_good_provenance_no_conflict_is_neutral

This check says: a fully good origin record, with no clash, gives Neutral. The stricter date-checking did not break the normal good case.

Example: A receipt with today's date and a clear shop stamp is accepted without fuss.

### 385. T_A64_4_good_provenance_good_revision_is_neutral

This check says: a good origin record together with a good updated record gives Neutral. Both proper parts still pass together.

Example: A diary entry that is dated, signed, and neatly corrected raises no flags.

### 386. T_A64_5_future_provenance_plus_evidence_conflict_is_conflict

This check says: if the origin record is dated in the future, but the evidence items also clash, the result is Conflict, not Pause. The clash is reported first.

Example: Two witnesses disagree about a car crash, and their statement is dated tomorrow — you flag the disagreement first.

### 387. T_A64_6_future_provenance_plus_structured_conflict_is_conflict

This check says: if the origin record is dated in the future, but the formal claims also clash, the result is Conflict, not Pause.

Example: A forecast dated tomorrow says both "storm" and "calm" for today — you flag the clashing forecast.

### 388. T_A64_7_revoked_bound_no_conflict_is_pause

This check says: under the newest rule, a revoked signed safety note still gives Pause when nothing clashes. The earlier stricter safety-note check was kept.

Example: A cancelled gym membership card still does not open the door.

### 389. T_A64_8_empty_provs_no_conflict_is_pause

This check says: under the newest rule, having no origin record at all still gives Pause when nothing clashes. The missing-input rule was kept.

Example: A parcel with no label at all is still held, not delivered.

### 390. T_A64_9_empty_bounds_no_conflict_is_pause

This check says: under the newest rule, having no signed safety note at all still gives Pause when nothing clashes. That rule was kept too.

Example: A ladder with no safety check tag is still kept out of use at work.

### 391. T_A64_10_no_auth_provenance_no_conflict_is_pause

This check says: an origin record with no proof attached still gives Pause under the newest rule when nothing clashes. The old origin check was kept alongside the new date check.

Example: An unsigned note saying "trust me" is still not accepted at the bank.

### 392. T_A64_11_future_provenance_at_later_now_is_neutral

This check says: the same future-dated origin record gives Neutral once time has caught up (it is now time 50, matching its date). The date check is about "not yet," not a permanent ban.

Example: A ticket for Saturday does not work on Monday, but it works fine when Saturday arrives.

### 393. T_A64_12_old_neutral_new_pause_same_inputs

This check compares old and new rules on the same inputs: a future-dated origin record at time 0, everything else fine. The old rule wrongly gave Neutral because it ignored dates, while the new rule gives Pause, which is the fix.

Example: An old calendar app accepted a meeting invite dated before it was sent; the new one flags the impossible date.


---

Pattern, not proof. Backbone, not throne. — johnsimplified.nl
