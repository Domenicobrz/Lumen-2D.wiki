Every primitive in Lumen-2D can be associated with a material, currently materials can be divided in non-emitters (Lambert, Microfacet, Dielectric, ContributionModifier) and emitters (Emitter, LambertEmitter, BeamEmitter)

### Lambert
```javascript
import  { LambertMaterial }  from  "./material/lambert.js";

...

let material = new LambertMaterial({ 
    opacity: op, /* between [0...1] -- optional, try it :) */ 
    color: [r,g,b] /* the amount of light reflected from this material 
                      every value is expected to be in range [0...1] */ 
);
```
### Microfacet
```javascript
import  { MicrofacetMaterial }  from  "./material/microfacet.js";

...

let material = new MicrofacetMaterial({ 
    opacity: op /* same as lambert */
    roughness: rn /* between [0...1] -- optional */ 
});
```
### Dielectric

An extension of MicrofacetMaterial that also handles refraction

```javascript
import  { DielectricMaterial }  from  "./material/dielectric.js";

...

let material = new DielectricMaterial({ 
    opacity: op /* same as Lambert */
    roughness: rn /* same as Microfacet */ 
    ior: i /* index of refraction -- optional */
    transmittance: t /* how much light is reflected vs how much is transmitted -- optional */ 
    volumeAbsorption: [r,g,b] /* how much light is absorbed as light passes through the medium -- optional */
});

// optionally, you can also specify Sellmier's Coefficients
material.setSellmierCoefficients(
    9 * 1.03961212,
    9 * 0.231792344,
    9 * 1.01046945,
    9 * 0.00600069867,
    9 * 0.0200179144,
    9 * 13.560653,
    1
);
```
### ExperimentalDielectric
Same as Dielectric but with two additional properties to control the strenght of refracted vs reflected rays
```javascript
import  { ExperimentalDielectricMaterial }  from  "./material/experimentalDielectric.js";

...

let material = new ExperimentalDielectricMaterial({ 
    ... /* other parameters same as Dielectric */
    reflectionStrenght: rls, /* controls the strenght of reflected rays */
    refractionStrenght: rfs, /* controls the strenght of refracted rays */
});
```
### ContributionModifier
Radiance passing through a primitive with this material will be multiplied by `modifier` if the light ray is entering the primitive, and divided by  `modifier` if it exits it

The same effect can be achieved with the offscreenCanvas with much better performance
```javascript
import  { ContributionModifierMaterial }  from  "./material/contributionModifier.js";

...

let material = new ContributionModifierMaterial({ 
    modifier:  0.5
});
```

### Emitter

Used for light sources, will take a random point from the primitive and will cast an omnidirectional light from it each time a photon is sampled

```javascript
import  { EmitterMaterial }  from  "./material/emitter.js";

...

let material = new EmitterMaterial({ 
    opacity: op, /* same as Lambert */
    color: [r,g,b], /* light source color, is NOT required to be in the range [0...1] or [0...255] */
    sampleWeight: sw, /* read below -- optional */ 
    samplePower: sp /* read below -- required only if using a function as a color value */
});
```
Each light source is sampled with a probability that increases with the strenght of the values inside `color`, so the stronger the light source, the more often it is sampled among the available pool of light sources. To change the "sampling strenght" of a lightsource (e.g. if you have a very bright light source but you don't want to draw too many samples from it) you can change the `sampleWeight` parameter

`samplePower` is required when a function is given to the `color` parameter to emulate spectral rendering, since we can't know before hand what's the return value from that function, we can't use the `color` parameter directly to estimate the power of the light source, thus `samplePower` will be used instead as an hard-coded value to estimate how many samples to draw from this light source

Read the page on Spectral Rendering to know more about how to use wavelengths instead of rgb color values for emitters  

### LambertEmitter

Same as Emitter but will fire photons by sampling directions from a lambertian BRDF,  `EmitterMaterial` will instead sample photons with equal probability from the hemisphere of directions around the normal of the sampled point

```javascript
import  { LambertEmitterMaterial }  from  "./material/lambertEmitter.js";

...

let material = new LambertEmitterMaterial({ 
    opacity /* same as Lambert */
    color: [r,g,b] /* same as Emitter */
    sampleWeight: sw /* same as Emitter */ 
    samplePower: sp /* same as Emitter */
});
```

### BeamEmitter

Same as Emitter but can specify a direction and the light source will only emit photons in that direction

```javascript
let material = new EmitterMaterial({ 
    opacity /* same as Lambert */
    color: [r,g,b] /* same as Emitter */
    beamDirection: [x,y,z] /* the direction along which photons are emitted, doesn't need to be normalized */
    sampleWeight: sw /* same as Emitter */ 
    samplePower: sp /* same as Emitter */
});
```