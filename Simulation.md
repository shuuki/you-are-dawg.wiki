### [[LAND]]

1. **Elevation**
  - start with a coarse noise map, from high to low
2. **Material**
  - chance for any of the base materials, weighted by elevation
  - low chance for rare materials everywhere
3. **Climate**
  - Firmament
    - Sun
    - Moon
  - [[Weather]]
    - Wind
    - Humidity
    - Cloud Cover
    - Precipitation
  - Illumination Cycles
    - calculated by weather and motion of the firmament over time
    - light is measured in hours per year, averaged per day or season
4. **Actors**
  - [[Plants]]
    - tend to favor certain climes, elevations, materials, elevations
    - live and die based on climate over time
  - Animals
    - will spawn in certain climes, near plants, on materials
    - also counts bugs
  - Humans
    - may appear anywhere, weighted toward regions with high resource count
      - look at all: material, climate, plants, and animals
  - Architecture
    - may appear anywhere, occurs more frequently close to humans
    - has different shapes depending on density of humans and shape of area
    - paths between architecture in some cases
      - a lot of architecture is defined as a settlement at a certain size
      - chance to spawn rare architecture like airports, bars
  - Machines
    - may appear anywhere, more common near humans and architecture

> "Is there any way to simulate erosion over time? To perhaps calculate the angle of repose in elevation materials to define cliffs, plains, and so on?" /m

---

## INTERACTIONS

- plants/climate
  - will these plants survive when it gets cold and other questions
- plants/plants
  - maybe odd little interactions when plants grow into each other
- plants/animals
  - these are interactions like poisoning, feeding
- animals/animals
  - the strong eat the weak, everyone fights everyone, maybe some help
- humans/plants
  - maybe humans tend to grow crops given the right conditions
- humans/animals
  - same thing as animal/animal, humans just get their own rolls
- humans/climate
  - maybe this influences architecture, maybe sometimes humans freeze to death
- machines/climate
  - machines are weird, show up in all sorts of places


---
## EXAMPLES

### plants
  - mushroom
    - grows in dark places
    - needs moisture
    - life stages
    - spored (not visible)
    - ripe (edible)
    - overripe (drops spores)
  - #### grasses
    - grass
    - grows on dirt
    - needs some light and some rain  - 
    - life stages when needs are met
      - seed
      - sprout
      - baby
      - mature
      - ripe (drops seeds)
    - reed
    - grows near water
    - need little light and lots of water, ignores rain
    - sometimes drops seeds
    - life stages
      - stagnant (when directly in water, eventually dies)
      - regular (when close to water, drops seeds)
      - dry (when too far from water, eventually dies)
  - #### trees
    - twisted juniper
    - grows on slopes
    - needs lots of light
    - doesn't need water, ignores rain
    - drops seeds always
    - life stages
      - regular
      - extra twisty (has lived for a long time)
    - pine
      - grows on dirt and sand
      - needs some light
      - drops seeds during autumn and winter
      - life stages
### creatures
  - drop bones or stuff on death
  - chance to die
  - chance to reproduce

  - #### animals
    - dawg
    - spawns at the beginning
    - moves around whenever
    - goes everywhere
    - eats anything
    - makes shit
    - drinks water
    - makes piss
    - chance for mammalian reproduction
      - this'll be waaaaay later in the ruleset
    - squirrel
    - spawns near trees
    - moves around a lot during the day
    - goes everywhere with illumination
    - eats seeds and bugs
    - produces shit
    - chance for mammalian reproduction
    - bird
    - spawns everywhere
    - flies sometimes, walks other times
    - active during the day
    - goes everywhere outside
    - eats frogs and squirrels and seeds
    - produces shit, chance to shit out any seeds eaten
    - chance for egg reproduction 
    - frog
    - spawns near water and foliage
    - moves day and night
    - stays close to water
    - eats mosquitos
    - produces shit
    - chance for egg reproduction
    - beast
    - spawns near caves
    - goes everywhere
    - moves during the night
    - eats everything
    - makes shit
    - makes piss
    - doesn't reproduce
    - snake
    - spawns anywhere
    - moves day and night
    - eats everything
    - makes shit
    - reproduces with eggs
  - #### bugs
    - mosquito
    - spawns near water
    - moves day and night
    - stays close to water
    - chance for egg reproduction
    - eats humans and squirrels
    - beetle
    - spawns near plants
    - moves day and night
    - goes everywhere
    - chance for egg reproduction
    - eats plants and shit
  - #### humans
    - eats everything except other humans
    - produces shit
    - chance for mammalian reproduction
    - some classes:
    - farmer
      - spawns near water and trees and grass
      - moves most during the day
      - stays close to architecture
    - traveler
      - spawns near asphalt or concrete or architecture
      - active always
      - stays close to asphalt
    - pilot
      - spawns near bars
      - active during the night
      - stays close to architecture
  - #### machines
    - war machine
    - spawns near concentration of bones
    - never moves unless activated
    - doesn't reproduce
    - harvester
    - spawns near crops
    - moves if humans are near and active
    - doesn't reproduce
    - car
    - spawns near roads
    - doesn't move unless activated
    - airplane
    - spawns near airports
    - doesn't move unless activated

-----------------------------------------------

## reproduction
  - mammalian
    - requires two alike creatures
    - one carries child during gestation (mother)
    - child spawns next to mother after gestation period
  - egg
    - requires only one of creature type
    - if two alike creatures meet, chance to produce fertilized egg
    - always a low chance to lay eggs (mother)
    - egg is either fertilized or unfertilized
      - if unfertilized, will disappear after some time
      - if egg is encountered by the same species as dropped it, chance to fertilize
      - if fertilized, will hatch after gestation period
      - hatched offspring replaces egg on spawn
