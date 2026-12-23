# Living Frontier
## The game we mean to make

**Editorial draft 2 · 23 December 2026 · Writing, research and paper validation only**

A single-player fantasy role-playing game about living several lives in the same changing place. You can spend years becoming good at something, teach someone else to do it, walk away, and come back to discover what they made of the opportunity.

[The experience](#1-the-experience) · [World rules](#2-what-the-world-owes-the-player) · [People](#3-a-life-has-a-history) · [Work](#4-from-the-bench-to-another-town) · [Adventure](#5-into-the-field) · [Scope](#6-what-we-can-responsibly-promise) · [Validation](#7-how-we-find-out-whether-it-works) · [Remaining decisions](#8-the-unfinished-interview) · [Writing procedure](#9-how-this-document-continues)

### How to read this document

Use this as the single narrative entry point for the game. It brings the experience, constraints, risks and unanswered questions into one place. The [decision register](00-governance/decision-register.md), [open register](00-governance/open-register.md) and detailed chapters are the supporting record in the same repository. If they disagree, flag the discrepancy before relying on the affected passage. This draft grants no authority to begin implementation.

| Evidence label | Meaning in this edition |
| --- | --- |
| **Main** | Recorded in the accepted handbook at [83b7393](https://github.com/timothyjrainwater-lab/Living_Frontier/tree/83b739360c6380d7d27ed48ac07b9783814da28f). |
| **Pending** | Operator decisions or directions carried in the open amendment sequence [1](https://github.com/timothyjrainwater-lab/Living_Frontier/pull/1) → [2](https://github.com/timothyjrainwater-lab/Living_Frontier/pull/2) → [4](https://github.com/timothyjrainwater-lab/Living_Frontier/pull/4) → [5](https://github.com/timothyjrainwater-lab/Living_Frontier/pull/5) → [6](https://github.com/timothyjrainwater-lab/Living_Frontier/pull/6). Read through [7a9de47](https://github.com/timothyjrainwater-lab/Living_Frontier/tree/7a9de476c109f8aaa329bd483841169b8938f8d2). All five were open at review. |
| **Interview** | Operator intent recovered from the design conversation. Preserve it for reconciliation. The reviewed main register alone does not establish these details. |
| **Proposal** | An editorial recommendation, example or test awaiting review. |
| **Open** | No final rule. An implementation agent must return the question to the author. |

Each label applies to its passage until the next qualification. Merging a narrative summary should never silently settle an open question. The two uses of “B” in earlier discussions refer separately to the order of writing and to modular infrastructure.

## 1. The experience

**Interview · 23 December, settlement opening.** The intended opening is survival-first, inspired by Valheim: the player begins with almost nothing, establishes food and shelter, builds a first house and initially performs the work personally. A settlement develops as the player chooses to accommodate more people. The exact starting inventory, location and tutorial are open. The world may already contain other people and settlements; the opening does not require an empty planet.

*Illustrative later play through one family. The events are possible outcomes, with no prescribed quest or guaranteed ending.*

You recognize the workshop by the stupid little bend in the wall. Years ago you built around an awkward corner of your yard. You had to turn sideways to get a long beam through the back door. You fixed the door before you drew up the plans. You kept the bend.

Now you're standing in a town you've never visited, looking at the same wall. Someone bought a copy of the plan, brought it here and found enough reason to spend good timber on it. The smith who works here has never met you. You might be playing the daughter of the person who drew it.

That moment asks quite a lot of the game. A plan must survive the sale. Someone must want it, move it and decide to use it. A second site must accommodate it. People must do the work while your attention is elsewhere. The building must retain enough individuality for you to recognize it without a congratulatory message. And sometimes the plan should sit unsold in a chest.

Earlier in that life, the important decision might have been whether to risk the last usable board on a better piece of furniture. Later it might have been whether to train an apprentice and trust them with the next order. Now it might be whether to follow the merchant's route and see where else the design went. **The scale of your responsibility changes. You still live in the world you helped change.**

The game should also sustain a person who never owns a workshop. An explorer can bring home knowledge of a shorter route. A guard can become a commander or spend a lifetime protecting one place. A scholar can turn years of study into a single costly object. Each life should have choices worth making before it connects to the rest of the world.

**Editorial interpretation.** The guiding experience is agency with consequences and a chance to leave a recognizable trace. Sanctuary–Fractal is a philosophical influence. “Meaningful Trace” describes an aspiration here. Neither supplies an extra mechanical rule. A player who never learns how the game was made should still have a reason to return.

## 2. What the world owes the player

### An honest answer to an attempted action

**Main · I.00.** Take a pick to the town square. If the character can start digging, ownership alone cannot stop the swing. A licensed worker and a trespasser striking the same stone under the same conditions make the same sound. A guard needs a route to that information. Someone hears it, sees the spoil, reports it or discovers the damage later. Whether that becomes a crime and how anyone responds remain open.

The handbook distinguishes four results. When a prerequisite prevents a start, explain the actual missing condition and charge nothing for work that never occurred. When an attempt begins and fails, apply the costs, traces and partial consequences its entry specifies. On success apply the result and its costs. When no rule exists, identify the missing action outside the fiction. A malformed request cannot cause an in-world event. Never explain an omitted action by inventing a local custom.

An unfamiliar activity can be tried if its authored prerequisites are met. Instruction can be a real prerequisite. Targeting a particular hidden object requires discovering it. Searching the area remains a separate possibility. These distinctions apply to family members, strangers and the player alike.

**Interview · Q15.** One simulation, called Box, decides the outcome. The map, workbench and combat view convey what the actor attempted. Lens presents the result. Spark handles expression and character voice. A beautifully narrated success cannot turn a failed check into a finished sword. The Table is a reference for the division of responsibility. **Main · Q20** requires inspection before reusing any implementation.

### One clock, several lives

**Main · 01.01 and 01.03.** Length, mass and time use metres, kilograms and seconds. Area and volume follow from length. A spoken or displayed unit changes the description only. Simultaneous actions need a consistent order. A combat round, calendar and workday still require their own definitions.

Close the application and time stops. During play the world continues around the active character. A speed control, a named activity and an extended period of accelerated simulation all spend world time. Show projected elapsed time and aging before commitment. Cancellation at that point leaves the clock untouched. Normal saves restore the saved world time while death and reload counts persist. Ironman disallows rewind. Branch preservation, counter presentation and interruption rules remain open.

**Interview · Q10–14.** A cavern can unfold close to real time. A period of research might occupy six months of the character's life. Neither example sets a mandatory ratio. While a parent travels, the player can tend the farm as a spouse or practise archery as an eligible child. Returning to the parent reveals the consequences of the same elapsed interval. Switching never grants a second use of those months.

**Interview · Q04.** After a defeat you should be able to look back through the last few fights and see the attack rolls and decisions that mattered. A descendant who finds an old artifact needs a different kind of history. Its origin and significant uses may matter long after a routine strike has been forgotten. The simulation must resolve each attempt correctly. How much of it can later be replayed, and at what cost, remains open.

### A body that has to do the work

**Main · 01.02, 01.03A, breath and Q08.** A beam can be light enough to lift and too long to fit in a bag. Strength governs handling. Within the carrying limit, additional burden progressively affects mobility and expenditure. Labels describe that relationship. Beyond carrying capacity the actor cannot walk, run, climb or swim under their own power. Beyond lifting capacity the object stays put. A failed effort may still cost stamina. Whether a voluntary pickup across the carrying threshold may begin is separately open.

If a strengthening effect expires halfway home, recalculate capacity immediately. An immobilized actor can drop the burden or transfer it somewhere reachable. A cart, helper or magical effect requires its own rule. Working animals obey the same principles. Breeding for Constitution is an eligible goal. Inheritance remains open.

Constitution governs exertion capacity. Burst, shift and journey describe different timescales of the same system. A hard swing, an afternoon of paving and a long march each have a cost. A short pause cannot silently restore a day's labor. Food enhances useful performance from a viable unfed baseline. Two solid foods and one drink give cooks a reason to care about combinations. Exceptional food can exceed an ordinary performance range within a cap. Roughly six tiers were discussed. No exact values or starvation death are authorized.

Air is separate. A mason standing chest-deep with an open airway can work while breathing. Submerge the airway and air declines even at rest. Strokes and work spend stamina and increase air consumption. Swimming practice improves efficiency. A submerged worker who becomes overloaded loses self-powered travel while air continues to fall. Reaching breathable air, receiving help or shedding the load can matter. The drowning sequence, recovery rates and special breathing effects remain open.

## 3. A life has a history

### Becoming competent

**Interview · Q01.** The original level-one starting direction applies to the initial player; the later immigration decision below explicitly permits higher-level incoming inhabitants. Experience can come from study, practice, production and adventure. A scholar earns experience in a library. That history should open different advancement choices from a month at the forge. The player retains some freedom to develop an attribute indirectly so an early career need not permanently close a later one. The example point allocations illustrate different ceilings. They do not fix an award schedule.

Skills require actual use. Some can be discovered through untrained activity. Others require a teacher or institution before practice is meaningful. Rehearsal earns experience even outside a crisis. The exact boundary between automatic improvement and eligibility to allocate advancement at level-up still needs reconciliation. Class levels remain part of the vision. Attack progression, saves, caster level, feats, multiclass prerequisites and the role of dice need explicit rules. The 3.5 SRD supplies vocabulary and precedents. Its tables do not fill blanks automatically.

**Pending · 09A.** Knowledge of Architecture and Engineering is a trained academic skill. Someone who can assess a span may lack the craft to cut its joints. One person can learn both. Assessment can fail, and the actual structure obeys 01.08 regardless of the assessor's opinion. A separate profession, copying expertise and rank calculations remain open.

### New people, new possibilities

**Interview · 23 December, population and recruitment.** The founder controls whether and when to expand. Constructing a bed with an adequate food source is the intended trigger for a new arrival, not instantaneous creation. A small rowboat physically delivers the newcomer at a waterside settlement. Inland arrival, travel delay, food eligibility, bed reservation and whether an additional explicit authorization is required remain open. The boat is an arrival representation; its origin, ownership and material accounting must be reconciled with world continuity. Do not assume every spare bed or replacement bed automatically creates another person without checking eligibility.

The founder can appoint a second-in-command and delegate infrastructure development and population expansion. This transfers authority to arrange work within the assigned responsibility, not exemption from material, labor, time or structural requirements. No targeted specialist ordering: each arrival is random and comes fully pre-built, including established attributes, class progression, skills and feats as applicable. The player cannot select or redistribute their prior advancement. The player must adapt staffing and future training to the people received. As the operator put it, “here's some more puzzle pieces. Figure out where it fits”.

Settlement population determines the range of possible incoming levels. Level one remains predominant, with decreasing probability toward the upper level. Operator examples, not approved balance thresholds: population zero to one hundred permits levels one to three, with level three at five percent; population two hundred permits levels one to five, with level five at five percent; population five thousand permits levels up to seven. Exact brackets, distribution, cap and sampling rules remain open. These examples supersede a universal level-one arrival requirement, not the shared character progression laws. No guaranteed profession or high-level arrival.

No rejection or recruitment reroll upon arrival. A newcomer is an independent character, not a selectable inventory item. The operator explicitly allows the possibility of killing an arrival; ordinary combat, death and applicable crime rules must resolve that act, without a recruitment-specific punishment or omniscient witness. Whether an inhabitant can voluntarily depart, be expelled, or move between settlements is open. No automatic replacement policy is approved.

### Kinship, death and succession

**Interview · Q03 and Q14.** The player follows a lineage. The starting region and generated history help determine relatives who already have ages, occupations and relationships. Eligible living family can include parents, grandparents, a spouse and children. A child must reach twelve before becoming playable. Control can return to a living parent. No switch resets a body, transfers skill ranks or kills the person left behind.

Death may transfer the player's attention to someone with a reason to recover the body. That survivor can seek costly resurrection or carry on without it. Raise Dead, Resurrection and True Resurrection are reference options. Their requirements, costs and availability need writing. A scroll kept at home is an example of preparation, with no approved price. Lost limbs may be restored through costly magic or addressed with crafted replacements, including enchanted augmentations. Their functional limits remain open.

When the family is genuinely extinct, the intent is that its unclaimed estate passes to the governing authority and play can begin with a different lineage. **Open.** If only an underage child survives, the family exists even though nobody is currently playable. The estate outcome in that case needs an explicit ruling. Ownership while parents live, legal access by relatives, guardianship, exact kinship limits and the effect of a later resurrection must be reconciled.

### Magic with a personal cost

**Interview · Q01–03 and Q06.** A prepared caster can possess a spell slot powerful enough for a spell they could never afford through spontaneous casting. Another character can develop both disciplines. When the prepared uses run out, a subsequent cast may draw on mana if the character knows how and can pay. The interface must make the resource choice legible. Practice and efficiency belong to schools of magic. A single favorite spell does not get its own advancement tree. Attribute mappings, prerequisites, recharge and costs remain open.

Magical manufacturing consumes experience as well as material inputs. A maker may try to salvage a failed work by spending further XP. Crossing a level threshold can temporarily reduce Strength, Constitution and Charisma. Learned skills and mental faculties remain. Recovered XP can remove the corresponding penalty. Current attributes govern what remains possible. Constitution reaching zero is fatal. The order of payment, attempt, recovery, first-completion XP and lethal depletion must be written before assigning values. A first completion is intended to grant experience. No perpetual process for generating XP through repeats is implied.

Guilds can therefore matter as places that cultivate experience and opportunities to practise. A life deliberately given or taken during creation could leave a distinctive property in the artifact. The magnitude and moral or magical consequences remain design questions. The Rod of Rotating is a case study. Its manufacturing cost remains the cost of its components pending a ruling. Earlier suggested prices, XP, duration, torque and speed are excluded.

Gods are real, procedurally generated participants. Their domains and expression draw on tabletop fantasy. Prayer can matter, and divine activity should be perceptible without routinely overriding the rest of the world. Divine intervention, clerical access, temples and public worship still need boundaries.

## 4. From the bench to another town

### Learning to make a living

**Interview.** When you need every scrap of income, an afternoon spent making one good sword can matter. The smith's competence determines the range of quality available. Your hands in the crafting activity determine where this attempt lands within it. An excellent apprentice sword and a poor apprentice sword can perform differently and attract different buyers. A player's dexterity at the controls cannot give an apprentice a master's range. Box resolves the measured input and any costs of failure.

Later you might put an apprentice at that same bench. Automated work can vary inside the worker's capabilities. The apprentice uses tools, stock and time, gains relevant experience and produces goods that can reach the shelves. You may train the apprentice, do the difficult orders yourself or leave town. Leaving preserves the accomplishment of establishing the shop. **Open Q31** asks how badly the enterprise itself can fare, including whether mismanagement can cost you ownership.

**Interview scope.** The intended material culture reaches from mining, forestry, farming and animal husbandry through weapons, armor, textiles, dyeing, tailoring, carpentry, furniture and building. Kitchens, breweries and taverns give growers and carriers customers. Alchemy, magical research and item creation need their own inputs and expertise. Transport and trade connect these activities. The writing obligation eventually reaches the garment, its cloth and its dye. The first recipe that needs cloth tells us which entries to write first. Separate profession titles for enchanting and civil engineering remain open.

### Governing a place

**Interview · Q24, 23 December.** A player may choose a life as mayor, manage population, assign work and participate in settlement governance and elections. The player may delegate infrastructure and administrative responsibilities to appointed people. A city-builder-like experience is an intended possibility within the same world, not a mandatory career. Founder authority, elected authority, ownership, eligibility, election procedure, terms, removal, worker consent and voluntary departure remain open. In particular, losing an election and becoming an ordinary citizen was asked but not answered. Do not treat founding a settlement as permanent political entitlement or its automatic forfeiture.

**Proposal.** Reuse population, work, construction, economic and security rules to support administration rather than creating a separate city-builder simulation. A mayoral role should expose meaningful staffing and resource decisions; exact interfaces and authority limits are not approved.

### Where the last sword went

**Pending · 01.18 and 32A.** Sell the last sword in a shop and the buyer has the sword. The shop has an empty place. A new one can arrive from the back room, another smith, a delivery or fresh work at the forge. Each explanation needs a source. A sale changes ownership. A carrier can have custody of goods owned by somebody else. Production changes their form. Consumption, loss, salvage and incorporation in a structure each need an account of what remains.

A mine closure may take weeks to reach the weapons counter if there is enough iron in storage. A full warehouse may still be unable to fill an order if its stock is committed. A cart on the road represents incoming supply. A buyer cannot use that iron until it arrives. A surplus can serve another market, while excess that finds no buyer still takes up space. These distinctions should alter decisions to order, make, haul or wait. Prices, currencies, payment arrangements and demand calculations remain open.

Preserve quantities and origins for batches of ordinary material. Preserve individual identities where the history matters, including artifacts, buildings and physical plans. One design may have several documents. Selling one copy moves that copy. A town needs local access to a plan, a reason to use it and the means to build. Commercial circulation requires no special intellectual property system. Copying labor, document format, cost and the precise history kept for descendants remain open.

### Giving someone a job they can finish

**Interview.** Founding a town gives you continuing authority to direct its development. The proposed election requirement was withdrawn. You go to a scheduled gathering, meet residents, lay out work on a map, assign responsibility and settle competing priorities. Weekly meetings are the working example. Cadence for small communities remains open. Holding a formal office is a separate question. Competence, travel, competing obligations and available supplies determine what residents can achieve between meetings.

**Main · 32A.** A player qualifies a reusable design by actually building a valid example. A preview has no physical effect. A structure that fails still leaves material in the world. It gives no one a qualified plan. Authored designs give earlier settlements and NPCs a starting repertoire. The structure is always included. Furniture, workshop equipment and preparation tasks are selectable layers. Omitting the preparation instructions leaves the new site subject to every physical requirement. The furnishing catalog remains open.

**Main · construction.** Each placed construction unit consumes processed material with mass. What can stand, how high it can rise and how far it can project depend on materials and support. The exact rules are an urgent gap in 01.08. Geological collapse is a separate open question.

**Pending · 09A and 32A.** A person trained in Knowledge (Architecture and Engineering) can interpret the design and assess the site. The assessment can be wrong. A carpenter, mason, stonecutter or laborer performs the physical work. One person may learn both sides. A favorable opinion cannot make an unsupported span stand. The profession of engineer and responsibility for copying documents remain open.

For a house, reproduce the qualified design. For roads, bridges, tunnels, walls and fences, assemble declared repeatable sections only where their connections are allowed. Validate the entire result under 01.08. If a settlement knows only a footbridge design, a request for a cart crossing may remain unresolved. Workers can recognize a suitable design without inventing one. Autonomous structural invention is deferred.

Walk the proposed house plot. Trees occupy one corner, a boulder blocks the entrance and the hill rises under the rear wall. Identify the clearing, cutting, hauling, excavation and grading actually required. Account for recoverable timber, rock and spoil. Check foundation conditions again before dependent placement. A design may prescribe a finished grade. It cannot erase an existing hill. Whether to record a target terrain shape or derive preparation entirely from site requirements remains open.

**Main · delegated work.** Seven houses require seven sites and seven separately accountable results. If supplies run short, check the available stock, reservations and inbound deliveries. Request production, purchase or haul within the authority granted at the meeting. A manager may redirect available workers within that remit. Oak promised to the smith stays committed. A builder waits for the relevant materials to arrive. Missing expertise calls for a qualified worker. A temporary obstruction clears when the obstruction moves. Structural incompatibility requires reassessment. Repeating a broken placement without a changed condition is forbidden. Partial work survives the delay.

### The road home

**Main and Interview · Q19.** A road earns its keep through exertion. A person or working animal spends less stamina crossing suitable prepared ground. How much this changes walking speed, rest frequency or total marching time is open. A mule's Constitution can matter to a breeder without deciding inheritance rates. Feeding the crew well can increase output. Baseline workers still work. Routine compulsory upkeep was rejected. Damage and voluntary repairs remain open.

A stone road needs quarrying, stonecutting, delivery and placement. A player can take a pick and shovel to the grade personally. A tunnel can preserve the ground above it. That makes an underground home and a mountain shortcut possible. A passage a person can walk through may be useless to a loaded cart. Opening a route changes physical access. Knowing the route exists is a separate event for each traveler. Storage format, ground stability, water movement and navigation updates need investigation. The same support questions recur when a worker dives to install a bridge footing.

## 5. Into the field

**Interview · Q09 and Q15–18.** Arrive in a generated landscape with a past. Local resources, family histories and previous work should explain why people and buildings are here. Repeated house designs can be familiar even when the valley, inhabitants and relationships differ. How much history must be simulated in detail remains open. The world should be able to account for the settlement it presents.

Travel in first person. When a fight begins, take a third-person view of turn-based action in the same place. The door, slope, packs, wounds and positions travel into the fight with you. Your ordinary party has three members including you. Your two companions act for themselves. A larger expedition can include allied NPC parties. Multiplayer is outside this project.

Before the fight, use the Tactical Sketchbook to plan a formation, movements, actions and alternatives. A short sequence might tell a companion to screen the caster if the passage is open and the caster is exposed, or fall back if the passage closes. The three-turn example illustrates a manageable horizon. The named plays Hammer and Anvil, Fighting Withdrawal, Opening Salvo, Protect the Caster and Capture illustrate possibilities. Practice earns measured experience. Rehearsal, mistakes and a changed battlefield give the plan consequences. Exact duration, conditions, initiative and the cost of changing orders remain open.

**Pending direction · Q23.** A household may need a watch. A settlement with several approaches may need assigned posts, relief shifts, a drill ground and someone responsible for the guard. You can take responsibility or delegate it. An army needs a reason to exist. Crossing a population threshold alone cannot produce trained soldiers. A guild career and rank-dependent authority are possibilities. The three-person adventuring party stays distinct from the people an officer is authorized to direct.

The commander has a body on the field. From horseback you can ride to a position and give an instruction. A flag is useful only if it can be seen and understood. The playbook can guide a formation outside your immediate reach. The proposal to scale the Sketchbook works only if people can still act when instructions fail to arrive. The camera cannot supply knowledge that no one has acquired. Exact channels, signal delays, rank limits, drills, supply, large engagements and independent faction warfare remain open.

**Open · Q25–26.** The depth and distribution of dangerous sites, and the lasting effect of destroying a spawning source, are separate decisions. A deep expedition should put preparation, companions and the cost of getting home to work. The handbook still owes the operator the rules that make a return visit meaningfully different.

## 6. What we can responsibly promise

**Proposal · feasibility judgment.** The most credible first experience is a small place worth returning to. Give one household a livelihood, a neighboring buyer, a route between them and a reason to leave. Let another member of the household take over. The hardest claim is that the same people, goods and commitments can survive a change of viewpoint, a long absence and an unexpected intervention. The team has no evidence yet that the desired world size, simulation rate and terrain detail can coexist on a target machine.

### Where to draw the first boundary

**Revised proposal · survival-first scope.** Start the experiential paper sequence with one founder, food, shelter, a bed and one delayed arrival. Then follow one workshop, one household, one other settlement and one disputed delivery. Keep only the people, goods and locations needed to make the decisions intelligible. Write a quiet day, a failed day and a day seen through someone else's eyes. Add one encounter with two autonomous companions once these accounts agree. Demonstrate the effect of a better route next. Reserve the recognizable workshop abroad as a later test of the full promise.

The player-facing complexity can grow with the settlement: personal survival, shared work, delegated production, then administration and security as circumstances warrant. This does not prove that distant settlements are computationally free or that their rules can be omitted. Population examples up to five thousand are design illustrations, not performance commitments. Weighted character generation is a candidate for a relatively bounded mechanism; staffing, scheduling, pathfinding, history and political behavior at scale remain unmeasured.

**Proposed paper tests.** A bed without sufficient food cannot qualify; a qualifying arrival is delayed; a pre-built arrival cannot be rejected or customized; a mismatched recruit creates a staffing decision rather than a reroll; a delegated building order obeys ordinary construction rules. Test duplicate bed claims, destroyed beds, changed food availability during transit and a founder absent at arrival. Expected outcomes for these edge cases remain open. No simulation has been run.

Protect the ability to act personally, delegate real work, live through another family member and return to consequences. Reduce the number of concurrent settlements, trades, designs, spells and combatants first. A smaller map still has to let a player dig under a building. A smaller economy still has to explain where the chair came from. These limits describe a proposed proof of the design. They set no release scope.

| Question | Feasibility assessment | Cheapest credible check and response if it fails |
| --- | --- | --- |
| Can a manager act without constant correction? | A finite list of tasks and blockers is comparatively bounded. Conflicting priorities and circular dependencies are the risk. | Trace two projects needing the same lot. If both get it or neither can explain the wait, simplify allocation before adding trades. |
| Can edited terrain remain usable? | Excavation, support, water and routes interact. A tunnel can change several systems at once. This is a high uncertainty area. | Draw one cross-section before and after digging. Trace person, cart and water separately. Limit the test region and the number of water interactions before sacrificing overburden. |
| Can the world run six months ahead? | A shortcut can spend the same goods twice, miss an interruption or give an observer impossible knowledge. | Compare an ordinary account to an accelerated account with the same events. Split long intervals at consequential changes. Reduce simultaneous activity if causality fails. |
| Can distant history remain affordable? | Keeping every footstep and simulating every idle person at combat detail would create unbounded work as the world grows. | Preserve commitments, quantities, locations and significant transitions. Later measure save growth, time to resume and outstanding work. Reduce history depth before losing a unique object's origin. |
| Can command stay intelligible? | Large turn-based battles risk long waits even if computation is fast. | Play a missed order with two groups. Count decisions, waiting and unexplained outcomes. Keep engagements local until the player can follow both groups. |
| Can the handbook actually be finished? | Every new material, profession and exception multiplies dependencies. | Follow one product to its destination. Record unresolved dependencies. Hold new catalog families until each missing rule has an owner and a test. |

**Research boundaries.** [Factorio's account of sleeping entities](https://www.factorio.com/blog/post/fff-148) gives a precedent for avoiding idle work. [Epic's navigation invokers](https://dev.epicgames.com/documentation/unreal-engine/using-navigation-invokers-in-unreal-engine) demonstrate localized navigation generation. [Factorio's blueprint parameters](https://www.factorio.com/blog/post/fff-392) demonstrate controlled reuse. Applying these ideas to blocked workers, changed passages or declared bridge sections is an inference. None establishes that a distant caravan can navigate an arbitrary new tunnel, that a span will stand or that this combination meets a performance target.

**Open engineering evidence.** A future, separately authorized investigation should measure busy and quiet cases on the same machine. Record peak memory, frame time during a terrain edit, delay before a route becomes usable, world time advanced per real second, save growth and time spent waiting for a turn. Report the number of active people, altered regions, projects and events with each result. A fast empty world proves little. The reference configuration of an RTX 3080 Ti and 32 GB of RAM has no approved status as a minimum. No engine, compression technique, acceptable delay or population budget has been selected. No existing code from The Table is assumed reusable.

### What the player should find difficult

**Proposal · editorial test.** The [Falcon discussion supplied for this review](https://www.youtube.com/watch?v=eEyetC6-Oo4) raises questions about novelty around 05:51, the value of struggle around 10:09, controls and camera around 12:10, and creative direction around 16:11–19:44. Treat those arguments as prompts for evaluation. They supply no evidence of player response to this game.

The first time a merchant carries your plan abroad, seeing the idea work may be enough. On the next trip, what makes the choice interesting? Perhaps the merchant has room for the plan but the receiving town lacks the right timber. You could arrange a shipment, spend your time elsewhere or accept that the design may never be built. If every copy inevitably creates a workshop, the discovery soon becomes predictable.

Keep the hard choice of leaving the bench to someone less experienced. Remove the need to repeatedly tell that apprentice where the same boards are kept. Keep the danger of diving with a heavy load. If the camera hides the surface or the player cannot tell breath from exhaustion, fix the presentation before tuning the danger. Judge a new system by the decision it gives a person on an ordinary day, the consequences they can perceive and the work it asks them to repeat. The operator owns that editorial choice.

## 7. How we find out whether it works

**Proposal · paper validation.** These are acceptance cases. No simulation has been run. They specify what an author must be able to account for and what a later player should be able to understand.

### First product, a wooden chair

Begin at the buyer's end. Somebody needs a place to sit. There must be a way to learn of that need, a reason to accept the job and a way to deliver a usable object. Follow the work backward until every input has a source. Then tell the day forward.

| Moment | What the account must show | What would invalidate it |
| --- | --- | --- |
| Obtain wood | A source, a worker with access and tools, time spent, usable yield and what remains at the source. | Cutting a tree silently supplies finished furniture stock. |
| Prepare stock | A real place to work, tool availability, processing, usable pieces and offcuts or losses. | The same timber remains available as a log and as boards. |
| Move it | A carrier, a reachable path, fit, mass, load, time and destination. | The bench uses wood still in transit. |
| Make it | A named method, required pieces, competence, labor, quality range, failure consequences and recoverable remnants. | A recipe requires a nail with no means to acquire it, or a failed job refunds spent effort without a rule. |
| Deliver and use | A person accepts or declines the result. Track custody, agreed exchange, physical placement and whether someone can sit. | Sale deletes the chair or leaves a second one on the shelf. |
| Leave and return | A delegated worker faces another order and a real shortage while a family member is elsewhere. | The order completes by elapsed time alone, or changing characters resets the shortage. |

**Worked conflict.** Suppose the ready stock is sufficient for one chair. Two orders arrive. The meeting has already committed that stock to the first. The second worker can request more and do other authorized work. A promised delivery is delayed. At dusk the first chair may exist, the second order remains outstanding and the supplier can still account for the shipment. When the delivery arrives, the second job can resume if the worker, tools and site are available. Replay the account as a six-month absence with the same interruption. Any extra chair needs an additional source.

**What this exposes today.** The ordering conflict has an answer under D′. The actual chair still lacks an approved joint, measured yield, time, tool wear policy, quality test and terms of exchange. A chair assembled with joinery and one requiring metal fasteners would open different supply chains. No nail enters the catalog by assumption. This loop stays open.

### Second product, a usable road

Send the same load over the original route and record the carrier's exertion. Identify the site obstructions, ground preparation, processed paving, delivery and labor. Send the same carrier over the finished segment under comparable conditions. The expenditure should change for a physical reason. Repeat with a working animal. A more efficient trip may change what can be delivered in a day. The shop still has to receive each shipment.

### Tests that cross chapters

| Situation | Required observation |
| --- | --- |
| Licensed and unauthorized digging | Equal physical acts have equal detectable effects. Only informed observers can respond. |
| Temporary Strength expires underwater | The actor may lose self-propelled travel. Air continues to fall. Dropping reachable equipment can restore mobility. |
| The owner leaves while an apprentice works | No duplicated time, stock or experience. The returning owner can discover what occurred through available evidence. |
| A known plan reaches an unsuitable plot | Preparation has costs. An impossible span remains unresolved. No repeated collapse loop occurs. |
| A family changes viewpoint after a death | Age, skill, goods and elapsed time survive the switch. No automatic resurrection occurs. |
| A signal goes unseen | Under the proposed command test, the receiving group cannot execute a new instruction it never learned. Its earlier orders still have to be interpreted. |

Ask the reader playing the scene what they expected, what happened, how they know and what they would try next. Record a wrong guess caused by hidden information separately from a choice made with understood risk. If the answer to a routine shortage is always “go do it myself,” delegation has failed its purpose even if every kilogram balances.

## 8. The unfinished interview

### What to carry forward from Q01–22

This crosswalk locates the next unresolved part of each conversation. An interview answer can be clear enough to preserve while still needing a handbook amendment. Resolve discrepancies against the linked evidence before using any of these summaries as instructions.

| Question | Carry forward | Still owed |
| --- | --- | --- |
| 01 · Advancement | Levels, practice, meaningful training and school proficiency | Attribute eligibility, class tables, skill growth and resolver |
| 02 · Creation | XP payment, recovery, costly retries and risk to the maker | Ordering, limits, first completion, lethal outcomes |
| 03 · Death | Surviving family, optional recovery and eventual extinction | Incapacitated or underage survivors, resurrection requirements |
| 04 · Recall | Inspect recent fights, roughly three or four as the example. Retain significant histories. | Exact retention, craft review, deterministic replay boundary |
| 05 · Craft | Skill bounds quality. Performance matters. Delegated results can vary. | Inputs, tool effects, quality distribution and failure cost |
| 06 · Religion | Generated active gods and consequential prayer | Limits, access to divine spells and institutions |
| 07 · Limbs | Restoration and crafted augmentation | Fit, capabilities, tradeoffs and care |
| 08 · Hunger | Baseline plus food benefits | Tier effects, duration, shelter interaction |
| 09 · Players | Single player with autonomous allies | Expedition coordination |
| 10 · Closing | World stops while closed | Save boundary during a pending action |
| 11 · History | Normal and Ironman, death and reload accounting | Branches, visibility of counters and exceptional recovery |
| 12 · Acceleration | Speed controls and named skips with advance disclosure | Interrupts, cancellation after starting and concurrent events |
| 13 · Pace | Player chooses the rhythm | Calendar, aging and institutional schedules |
| 14 · Succession | Switch among eligible family while others live | Eligibility edges, access, ownership and responsibilities |
| 15 · Authority | Shared resolution across views | Validation, random outcomes and simultaneous intents in Chapter 02 |
| 16 · Prehistory | Existing lives and settlements have causes | Starting conditions, historical depth and retention |
| 17 · Templates | Authored parts in a generated setting | Starting library and variation limits |
| 18 · Plays | Conditional plans guide autonomous actors | Duration, training effects and interruption |
| 19 · Roads | Physical construction changes exertion | Surface and slope effects, route choice, voluntary repair |
| 20 · Reuse | Inspect before adopting any component | Future inspection only when engineering is authorized |
| 21 · Handbook | Write foundational laws and complete loops first | Reconcile early interview decisions and close dependencies |
| 22 · Works | Materials, supports, site work, modular infrastructure, swimming | Span rules, joins, terrain capture, water, canals, ports and dams |

### Q23 · The next decision

**Can two factions begin and pursue a war while the player is away?** A yes commits the handbook to explaining who initiates it, who leaves home, where supplies go, what ends it and what changes when the player returns. Command during a local emergency already has a direction. It does not settle this question.

**Law 0 comparison.** [Manor Lords](https://store.steampowered.com/app/1363080/Manor_Lords/) describes a town militia drawn from workers and the resulting economic disruption. [Bannerlord's published army changes](https://www.taleworlds.com/en/News/602) describe disbanding armies too weak to sustain an offensive. These are public accounts of behavior. Neither establishes an implementation suitable for this game. The useful distinction is that mobilizing residents and sustaining an independent campaign are separate design commitments.

| Operator choice | What the authors must explain | Tradeoff |
| --- | --- | --- |
| A · Include independent war in this handbook pass | Initiation, mobilization, provisioning, distant resolution, termination and consequences for households | Strong political independence, many new dependencies before the first local encounter is understood |
| B · Write local defense and delegated command first. Defer independent wars. | A real guard shift, a credible incident, missing workers, orders received or missed and return to duty | Tests command against existing systems while postponing the strategic consequences |
| C · Exclude independent faction wars from the intended game | Bound political conflict and explain which encounters remain possible | A firm reduction in scope that limits the future autonomy of factions |

**Recommendation · B, awaiting the operator.** Test a watch whose relief is late because the road is blocked. The guard knows the post, the replacement knows the obstruction and the commander may know neither yet. This exposes the value of communication, authority, fatigue and delegation with very few actors. It leaves an honest route to A later.

### Queue after Q23

Take one question per conversation step. Each needs its own comparison before a choice is requested.

| ID | Decision to prepare | Why the answer changes the prose |
| --- | --- | --- |
| Q24 | **Answered in principle:** player may hold formal civil office and manage settlement population/work. | Election loss, founder rights, ownership, appointment, succession and authority limits remain open. |
| Q25 | Can one labyrinth span novice to epic danger, or do sites have distinct ranges? | Determines how expeditions, warnings, retreat and resupply are written. |
| Q26 | Does destroying a deep source permanently end its output while wanderers and other sources persist? | Determines what a cleared place means years later. |
| Q27 | Is the reference machine a minimum, a target or just a comparison point? | Sets conditions for later performance evidence. |
| Q28 | Is the intended use personal, commercial or undecided? | Directs a separate rights and source review before distribution. No licensing conclusion here. |
| Q29 | What belongs to an original setting and what fantasy material should be retained from the SRD? | Directs naming, creature authorship, faiths and provenance. |
| Q30 | When separately authorized, should implementation proceed through clock and records, land and distance, characters, hauling, work and settlements, combat, dungeons, magical industry and politics? | This sequence is a proposal. The handbook already has a different writing order. |
| Q31 | Can a delegated business decline, close or be lost through mismanagement? | Defines what survives absence, what warnings reach the family and when intervention matters. |
| Q32 | Defer optional first-person fighting or describe it as another view of the same resolution? | Controls camera and input scope. Third-person turn-based combat remains the baseline. |

**Research queue, separate from votes.** No guessed coefficients. Keep precision and rounding, skill familiarity, practice limits, failure distributions, food and shelter benefits, prices, demand, yields, stamina and breathing rates, structural strength, migration time, spawn rates, population caps and challenge by depth open. The same applies to the Rod of Rotating's torque and speed, engine selection, terrain representation, water, pathfinding and simulation detail. Record units, evidence, assumptions and an example that could disprove each proposal.

## 9. How this document continues

**Main · governance.** GitHub holds the handbook. Changes pass through reviewable pull requests. The operator settles foundational law. The [volume map](00-governance/volume-map.md) organizes twelve volumes and forty-four chapters. The [contribution rules](../CONTRIBUTING.md) govern research and writing. A chapter title commits the project to asking a question. Approval of a mechanic requires its own evidence.

**Proposal · maintenance procedure.** Keep this file as the continuous, readable account. Put detailed measurements and acceptance rules in their owning chapter. Carry a changed decision through the narrative, the register, the open questions and affected tests in the same amendment. Identify the prior wording that it replaces. Date the evidence and preserve the reason for the change. If an upstream amendment changes before merge, reconcile the affected passages and status labels first.

1. **Recover.** Read the current decision, affected chapter, related open entry and pending amendments. Identify direct operator wording separately from examples, assistant recommendations and historical guesses.
2. **Research.** Name the smallest unresolved decision. Compare relevant games and primary documentation. Describe observed behavior, inference, costs, exploits and conflicts with existing rules. Mark gaps where no comparable evidence was found.
3. **Ask.** Present the real choice, tradeoffs, a recommendation and the consequences of deferral. Stop at one operator question. Preserve partial answers without extending them to adjacent questions.
4. **Write.** Describe an ordinary lived example, then a failure and a recovery. State who acts, what they know, what is used, what changes, how long it takes and what persists after departure.
5. **Audit.** Complete the twenty-point entry for each required rule. Check material, recipe, economic, character, mechanical, NPC, time, history and conservation consistency. Record the counterexample, expected result, actual evidence and remaining gaps. A proposed test still needs to be performed.
6. **Reconcile.** Have a reviewer trace every change back to the decision. After operator review and merge, verify the accepted text and update stale references. Leave unresolved choices visible.

### Immediate writing assignments

**First, reconcile the foundation.** Review the five pending amendments against main. Recover the interview-only decisions in sections 2–5 as individually traceable entries. Flag any disagreement over saved histories, skill allocation, eligibility or ownership. Keep Q23 unresolved; Q24 is answered in principle. Resume with one open question (Q23 or the outstanding election-loss follow-up) at a time while authors continue work that does not depend on its answer.

**Then finish the necessary Volume I rules.** Chapter 02 owes the distinction between rejected intent, failed effort and success in a complete resolution record. Section 01.08 owes a test for support, unsupported projections, changed foundations and the assembled structure. Section 01.18 owes the account of transformations, reservations, custody, waste and recovery. Connect them to time, mass, knowledge and exertion. Each needs an example that could fail.

**Then write the people, chair and road.** Volumes III–IV supply the worker and family. Write the chair to the depth demanded by its recipe and use. Follow the road through quarry, paving, delivery, work and travel. Reopen an earlier chapter whenever the account needs a rule it cannot cite.

**Stop condition for this phase.** A reader can describe what the player does, what another person can do without them, what it costs, how the world remembers it and which decisions are still withheld. Where the reader must guess, the manuscript needs another pass. The next deliverable remains prose and evidence. No implementation is authorized by this document.
