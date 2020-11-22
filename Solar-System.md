A solar system is the top level object generated. It always has a central sun and generally contains a variable amount of planets orbiting around it. We're assuming the sun is a simple sphere and is always at the center of the system. Also orbits are circular and of constant speed and radius.

## Attributes:
* Center, the center point of the system, also the center point of the sun.
* SunRadius, radius of the sun.
* Planets, array of planets.

## Parameters:
* Max/MinPlanets, two values used to clamp the amount of generated planets (integers).
* PlanetToSunRatio, this is a multiplier applied to the size of planets relative to the sun (0 > float <= 1).
* SpaceScaleMultiplier, a multiplier to the distance between each object in the system (float > 0).
* ObjectScaleMultiplier, a multiplier to the scale of every object in the system (float > 0).
* SunBufferMultiplier, a multiplier to the distance between the sun and the very first planet (float > 0).