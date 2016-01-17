# The Dawg's Cookbook

Dawg is always Dawg. No pronouns‽


----------

## Stats

All beings have stats to measure their place in Dawg's world. As the player character, Dawg has a slightly different set of stats from every other nonplayer character, though they have a lot in common.

### Stats Overview

Some stats (Health, Stamina, Agility) have two values: a maximum value and a current value. These stats can be depleted down to their minimum value, or restored up to the maximum, but will likely be somewhere between the two. Some stats (like the behavioral attributes Aggression, Curiosity, Boldness) have a single value on a range that can be a negative number, positive number, or zero. These stats can be used to weight the checks evaluating decisions or available choices. NPC-only stats (Perception and Friendliness) are irrelevant to Dawg so do not need to be tracked (Dawg's perception and friendliness are qualities the player decides, not something the game decides on its own). Special Dawg-only stats (like Notoriety, Bodycount) reflect these player decisions and feed back into NPC behavior checks, so the player has some extra control over how Dawg is treated in the world.

| Attribute    | Dawg | NPC | Measurement | Notes |
|--------------|----|-----|-------------|-------|
| Health       | ✓  | ✓  | 0 to _+n_ max | How much life a character has or how close to death they are.  |
| Stamina      | ✓  | ✓  | 0 to _+n_ max | Capacity for action that depletes with actions and restores with rest. |
| Agility      | ✓  | ✓  | 0 to _+n_ max | How quickly actions can be performed and how likely some actions are to be successful. |
| Aggression   | ✓  | ✓  | _-n_ to _+n_ | Influences likelihood of violence from a character and ferocity of attacks. |
| Boldness     | ✓  | ✓  | _-n_ to _+n_ | Indicates how assertive a character will be in encounters. |
| Curiosity    | ✓  | ✓  | _-n_ to _+n_ | Determines how attentive a character is to their environment. |
| Perception   | ✗  | ✓  | 0 to _+n_ | Ability to detect the player within _n_ radius. |
| Friendliness | ✗  | ✓ | _-n_ to _+n_ | Base attitude toward Dawg, influences NPC behavior and type of encounters. |
| Notoriety    | ✓  | ✗  | 0 to 100% | Multiplier on NPC perceptions in encounter checks. Modified by actions and items. |
| Bodycount    | ✓  | ✗ | 0 to _+n_ | Counts all the creatures Dawg has killed. Factors into some checks. |
| Rest         | ✓  | ✗  | 0 to 24 | Number of hours Dawg has rested in the last 24 hours. |

### Behavior Stats

These stats qualify available actions presented to the player or actions that NPCs take automatically. Player choices will influence these values for Dawg, where NPCs will generally get these values from their base class or individual type. Note: _negative_ and _positive_ do not represent moralistic judgements of behavior, rather these values indicate a numerical continuum on which these values can be placed (negative aggression is peaceful, positive curiosity is inquisitive, and so on). 

| Attribute    | Negative      | Neutral      | Positive    |
|--------------|---------------|--------------|-------------|
| Aggression   | peaceful      | cautious     | aggressive  |
| Boldness     | flighty       | wary         | bold        |
| Curiosity    | disinterested | uncaring     | inquisitive |
| Friendliness | hostile       | indifferent  | friendly    |


----------

## Encounters

Condition to start encounters

```flow
enter=>start: Dawg enters NPC's Perception radius
curious=>operation: Check NPC's Curiosity:>#curiosity-check
detect=>condition: NPC detects Dawg?
choice=>operation: Present Dawg Choices:>#dawg-choices
engage=>condition: Dawg engages NPC?
initiative=>operation: Check who gets Initiative:>#initiative-check
dawgup=>condition: Dawg gets Initiative?
attitude=>operation: Check NPC's Attitude to Dawg:>#attitude-check
neutral=>condition: NPC is Neutral?
hostile=>condition: NPC is Hostile?
end=>end: End, Indifference:>#indifference
continue=>end: Continue to Fighting or Socializing:>#fighting
social=>end: Continue to Socializing:>#socializing
fight=>end: Continue to Fighting:>#fighting
enter->curious->detect
detect(yes)->initiative
detect(no)->choice->engage
initiative->dawgup
dawgup(yes)->choice
dawgup(no)->attitude->neutral
engage(yes)->continue
engage(no)->attitude
neutral(no)->hostile
neutral(yes)->end
hostile(no)->social
hostile(yes)->fight
```

### Indifference

Nothing happens right away. This should be relatively common. Most denizens of the wasteland should acknowledge Dawg's existence but little more. With this outcome the player has access to Dawg's regular choices so it is possible to continue with an encounter even after initial indifference.

### Fighting

#### Dawg vs NPC

```sequence
participant Dawg
participant NPC
note left of Dawg: Check Initiative to decide who goes first \n Take turns making and resolving choices
note over Dawg,NPC: Dawg Choices
Dawg-->NPC: Choose Attack
note right of Dawg: Check Attack 
Dawg-->NPC: Choose Wait
note right of Dawg: Get benefits of Waiting
note right of NPC: Advance turn 
Dawg-->NPC: Choose Flee
note right of Dawg: Check if Fleeing succeeds
note right of NPC: If Fleeing succeeds, exit Fighting \n Otherwise, advance turn
note over Dawg,NPC: NPC Choices
note left of NPC: 
NPC->Dawg: Hits
note left of Dawg: Champion of the Wastes \n Attacks: Bite, Scratch
note right of NPC: Human Tough \n Attacks: Hit, Shoot

```

```sequence
participant Dawg
participant Bandit
note over Dawg,Bandit: Fight!

```

#### NPC vs NPC
```sequence
participant Squirrel
participant Frog
note over Squirrel,Frog: Fight!
```

### Socializing

```sequence
participant Dawg
participant Rose
note right of Rose: Friendly NPC \n Human Wanderer
Rose->Dawg: Talks to Dawg
 
```


### Checks

Rolling 

#### Detection Check

1. Find the NPC's curiosity modifier: Curiosity * Perception
2. Curiosity Modifier - Dawg Agility 
3. Roll 1d6


#### Initiative Check

Pits the Boldness and Agility of each actor against one other to see who is the quickest to act. 

1. Each actor calculates their Initiative: Boldness * Agility
2. Add all Initiatives together
3. Roll 1d

#### Attitude Check

1. Look at the NPC's reaction to Dawg (Friendliness * Notoriety)
2. Roll 1d6
3. Add roll value to reaction value
	- If roll
	- Otherwise

#### Attack Check
#### Flee Check

#### Reaction Check

### Choices

#### Dawg Choices

Wait
Attack

#### NPC Choices


| | | | | | |
|-|-|-|-|-|-|
| | | | | | |


## Inventory


### Items

spiked collar +10% notoriety
stealthy outfit decreases NPCs' curiosity


## NPCs

### Humans
Have names

#### Human Classes
Tough
Wanderer
Villager

### Animals

#### Animal Classes



## ////////////////////////////////

```sequence
Title: Here is a title
participant C
participant B
participant A
Note right of A: By listing the participants\n you can change their order
A->B: Normal line
B-->C: Dashed line
C->>D: Open arrow
D-->>A: Dashed open arrow
# Example of a comment.
Note left of A: Note to the\n left of A
Note right of A: Note to the\n right of A
Note over A: Note over A
Note over A,B: Note over both A and B
```

```flow
start=>start: An Encounter is in progress
e=>end
initiative=>operation: Check who has Initiative
dawgup=>condition: Dawg has Initiative?
start->initiative->dawgup
dawgup(yes)->e
dawgup(no)->initiative
```

```flow
st=>start: Start
e=>end
op=>operation: My Operation
cond=>condition: Yes or No?
st->op->cond
cond(yes)->e
cond(no)->op
```

| | | | | | |
|-|-|-|-|-|-|
| | | | | | |
