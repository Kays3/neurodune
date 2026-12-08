# Zebrafish retina and optic tectum

Open index.html and move the probe clock to follow a stimulus through retinal cells into the contralateral tectum. Compare wild type with altered synaptic transmission or photoreceptor loss. The fine patch contains 328 simulated retinal cells and 561 tectal sites. The atlas locates the simulated response anatomically. The circuit parameters and response traces are illustrative.

Run the three regression checks with Node.js from this directory.

```sh
node verify-resolution.js
node verify-degeneration.js
node verify-tectum.js
```

Atlas contours were extracted from BrainGlobe mpin_zfish v3.0. The extraction script records the source and coordinate sampling. [BrainGlobe atlas](https://brainglobe.info/documentation/brainglobe-atlasapi/usage/atlas-details/mpin_zfish.html) · [Original simulator and model notes](https://github.com/Kays3/geneformer-vs-brainiac/tree/40f3816d8381e0dab2c7194fc86cce1f4a71751f/zebrafish-brain-fm/retina-simulation)
