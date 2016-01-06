Actions are things dawg can do in the world. Some have costs, some have effects, some only appear in dialog or combat. Dawg can be [Friendly](#friendly), [Neutral](#neutral), [Aggressive](#aggressive), and [Fearful](#fearful)

### Friendly

| Verb      | Cost | 
|-----------|------| 
| lick      | 0    | 
| wag tail  | 1    | 
| roll over | 1    | 
| heel      | 1    | 

### Neutral

| Verb      | Cost | 
|-----------|------| 
| pant      | -    | 
| bark      | 1    | 
| howl      | 1-3  | 
| wait      | -    | 
| sit       | 1    | 
| lie down  | 1    | 
| walk      | 1    | 
| drink     | 1    | 
| trade     | 1    | 
| eat       | 1    | 
| mate      | 5    | 
| lunge     | 3    | 
| consume   | 2    | 
| defecate  | 1    | 
| dig       | 2    | 
| gather    | 4    | 
| gnaw      | 1    | 
| jump      | 2    | 
| paw       | 1    | 
| scratch   | 1    | 
| whine     | 0    | 


### Aggressive

| Verb      | Cost | 
|-----------|------| 
| bite      | 2    | 
| growl     | 1    | 
| snap      | 1    | 
| snarl     | 2    | 
| hump      | 2    | 


### Fearful

| Verb      | Cost | 
|-----------|------| 
| cower     | 0    | 
| whimper   | 0    | 
| yelp      | 0    | 
| squeal    | 1    | 




### example fight


~~~~~~~~~~ introducing the contenders ~~~~~~~~~~

~~~~~~~~~~
bandit
  - 6 AGI
  - 6 STA
  - dislikes animals, -1 DIS
  - 4 PER
  - attacks
    - punch
    - costs -2 STA
    - chance risky
    - causes -some hp
    - kick
    - costs -2 STA
    - chance risky
    - causes -some hp
    - shoot
    - costs -1 STA
    - causes -lots hp
    - chance tough
~~~~vs~~~~
dawg
  - 8 AGI
  - 6 STA

  - 6 hp
  - 0 notoriety
  - attacks
    - bite
    - cost -1 sta
    - chance 
    - causes -some hp
    - scratch
    - cost
    - chance
    - causes -less hp
    - tackle
    - -1 sta 
    - chance
    - causes -more hp
~~~~~~~~~~


~~~~~~~~~~ things that can happen ~~~~~~~~~~

first actor is the instigator, second actor is responder

see how they like you
  - disposition * notoriety
    - <= -1 is hostile
    - -0.99 to 0.99 is neutral 
    - >= 1 is friendly

check instigator agi / responder agi = current agi multiplier
  - it's either in instigator favor > 1
  - or in responder favor < 1
  - or evenly matched 0


agi multiplier * dice roll = success or failure


stamina
<= 0 can't do anything
> 0 good to go, ish



~~~~~~~~~~ a log of a fight ~~~~~~~~~~

dawg meets bandit.
(dawg came within 4 spaces of bandit so bandit can perceive dawg, sets off interaction.)

bandit doesn't like dawg.
(check resulted in -1 because dispo * notoriety)

dawg moves first.
(dawg has higher AGI than bandit)

dawg decides to bite.
(player got a list of actions and semi-arbitrarily chose to bite.)

dawg bites bandit.
(check succeeded.)

bandit decides to kick.
(machinations of the AI resulted in this choice, in this case i just rolled 1D3.)

kick misses dawg.
(it was rigged from the start, sorry bandit.)

dawg decides to tackle.
(player again totally randomly makes a decision.)

dawg tackles bandit.
(it works, somehow? dawg passed the die roll.)

bandit struggles.
(bandit has 0 stamina so it can't do anything, struggling is -1 so further drains. haha.)

dawg decides to scratch.
(again, decision gate.)

dawg scratches bandit.
(yeah, it worked.)

bandit is close to death.
(bandit can't do shit at this point. negative stamina, almost out of HP not even struggling anymore probably. decision gate at this point is kill/spare kind of sitch.)

dawg decides to bite bandit.
(cuz fuck that guy.)

dawg bites bandit to death.
(equal to or minus zero HP, baby.)

dawg devours bandit.
(some choice where you get to eat the humans you kill. nom nom nom.)


![doge is the winner](https://s3-us-west-2.amazonaws.com/s.cdpn.io/102827/doge-of-duty.jpg)