# The Chair — Crew Systems Design

## Philosophy

Crew are not resources. They're people. They have bad days. They fall in love with the wrong person. They get homesick. They surprise you with brilliance. They quit at the worst possible time.

The Sims proved that simulating human needs creates emergent stories. We apply that to space.

**Your crew is the soul of your station.**

## Individual Simulation

### Needs (6 needs, 0-100 scale)

| Need | Decay Rate | Satisfied By | Crisis at 0 |
|------|-----------|-------------|-------------|
| **Hunger** | Fast | Mess Hall, food quality/variety | Starvation → medical emergency |
| **Rest** | Medium | Quarters quality, shift length | Exhaustion → accidents, collapse |
| **Social** | Slow | Crew interactions, rec rooms, events | Depression → morale tank, quit |
| **Purpose** | Very Slow | Meaningful work, promotions, achievements | Apathy → poor performance, quit |
| **Safety** | Event-driven | Station condition, security, stability | Panic → refusal to work, mutiny |
| **Comfort** | Slow | Gravity, temp, personal space, amenities | Irritability → conflicts, complaints |

### Need Satisfaction Quality
Not all satisfaction is equal:
- **Basic food** restores hunger but poorly → morale penalty
- **Gourmet kitchen** with variety → hunger + morale bonus
- **Cramped quarters** → rest partially restored, comfort drops
- **Private suite** → rest + comfort + social (if shared)

Quality of facilities matters more than quantity.

### Skills (8 skills, 1-100 scale)

| Skill | Used For | Trained By |
|-------|----------|-----------|
| **Engineering** | Repairs, construction, maintenance | Working on modules, mentorship |
| **Science** | Research, analysis, scanning | Lab work, exploration data |
| **Combat** | Defence, boarding, security | Training facilities, actual combat |
| **Medical** | Healing, surgery, mental health | Medical bay work, emergencies |
| **Piloting** | Ship control, docking, exploration | Flight sim, actual missions |
| **Trade** | Negotiation, market analysis, contracts | Market work, deal-making |
| **Leadership** | Crew management, morale, delegation | Experience, command roles |
| **Social** | Diplomacy, counselling, entertainment | Interactions, rec room duty |

### Skill Growth
- Skills improve through use (logarithmic — easy to learn, hard to master)
- Mentor system: experienced crew train others (both gain XP)
- Specialisation bonus: focusing on 2-3 skills gives deeper unlocks
- Cross-training possible but slower
- Rust: unused skills slowly decay

### Personality Traits (2-3 per crew member, permanent)

**Positive**
- Brave — performs well under threat, volunteers for danger
- Genius — faster skill learning, random breakthroughs
- Social Butterfly — boosts nearby crew morale
- Tireless — slower rest decay
- Natural Leader — command bonuses when assigned as department head
- Lucky — better outcomes on random events

**Negative**
- Anxious — safety need decays faster
- Loner — social need barely decays, but causes friction in teams
- Greedy — demands higher wages, might steal
- Hot-headed — starts conflicts, but works faster when motivated
- Lazy — slower task completion, rest need decays faster
- Jinxed — slightly worse outcomes on random events

**Neutral**
- Perfectionist — slower but higher quality work
- Curious — explores systems independently (can be good or bad)
- Loyalist — won't leave, but expects loyalty in return
- Mercenary — no loyalty, but reliably motivated by pay

## Relationships

### Relationship Types
- **Acquaintance** → **Friend** → **Close Friend** → **Best Friend**
- **Acquaintance** → **Rival** → **Enemy**
- **Friend** → **Romantic Interest** → **Partner**
- **Any** → **Mentor/Mentee** (skill-based)

### Relationship Effects
| Relationship | Effect |
|-------------|--------|
| Friends working together | +10% efficiency, morale boost |
| Rivals working together | -15% efficiency, conflict risk |
| Partners separated | Social need decays faster for both |
| Mentor/Mentee | Faster skill growth for mentee |
| Enemy on station | Random conflict events, morale pressure |
| Best friend leaves | Morale hit, may follow |

### Social Dynamics
- Crew form cliques naturally (shared shift, shared quarters, shared traits)
- Department rivalries can emerge
- New crew face "outsider" period
- Station culture emerges from crew composition

## Crew Lifecycle

### Recruitment
- **Walk-ins** — Random crew appear at your docking bay (quality varies)
- **Recruitment posts** — Spend credits to advertise, better quality pool
- **Reputation** — High station reputation attracts better candidates
- **Poaching** — Hire crew from other player stations (expensive, diplomatic consequences)
- **Training programs** — Hire raw recruits, train them up (slow but loyal)

### Onboarding
- New crew have a 7-day settling period
- Performance reduced during settling
- Assigning a buddy (social crew member) reduces settling time
- First impressions matter — station condition at arrival affects baseline morale

### Career Progression
- **Crew** → **Specialist** → **Senior** → **Department Head** → **Executive Officer**
- Promotions require skill thresholds AND commander approval
- Promotions boost morale and purpose
- Skipping deserving crew for promotion causes resentment

### Departure
- **Voluntary quit** — Low purpose or morale, better offer elsewhere
- **Retirement** — Long-serving crew eventually retire (ceremony event)
- **Transfer** — Trade crew with other players
- **Death** — Station emergencies, combat, medical failure (rare but impactful)
- **Mutiny** — Extreme low morale + strong leader among crew → station takeover attempt

## Events

### Personal Events
- Crew member receives message from home (morale swing)
- Crew member discovers hidden talent (new trait or skill boost)
- Crew member gets sick (medical bay required)
- Crew member finds contraband (decision: punish or ignore)
- Two crew members start dating (reassign quarters?)
- Crew member requests leave (morale impact either way)

### Station Events
- Food spoilage (mess hall emergency)
- Power fluctuation (all needs affected)
- Hull breach (safety crisis, engineering emergency)
- Docking accident (crew injury risk)
- Inspection visit (reputation event)
- Celebration (morale boost opportunity)

### Commander Decisions
Events present you with choices:
- "Two crew members are fighting over a promotion. Promote one? Neither? Both (create new role)?"
- "A crew member wants to transfer to a rival station. Let them go (morale +), block them (morale -, loyalty test)?"
- "Your best engineer wants to switch to research. Allow it? You need engineers right now..."

**No right answers. Only trade-offs.**

## Morale System

### Station Morale (aggregate)
- Average of all crew needs satisfaction
- Modified by: events, commander decisions, station condition
- Displayed as a gauge (0-100)

### Morale Thresholds
| Range | State | Effects |
|-------|-------|---------|
| 80-100 | **Thriving** | +20% efficiency, recruitment magnet, random innovations |
| 60-79 | **Content** | Normal operations |
| 40-59 | **Strained** | -10% efficiency, occasional complaints, some crew looking to leave |
| 20-39 | **Troubled** | -25% efficiency, theft, fights, crew departures |
| 0-19 | **Critical** | Mutiny risk, mass departure, sabotage |

## Open Questions

- [ ] Crew count limits — performance vs simulation depth
- [ ] Death frequency — how rare should crew death be?
- [ ] Mutiny mechanics — what happens if the mutiny succeeds?
- [ ] Children — can crew have kids on the station?
- [ ] Alien crew — should non-human crew be a thing?
- [ ] Commander avatar — does the player have an in-game character?
- [ ] Crew transfer market — dedicated marketplace for crew trades?
