# Little Pond

A small, playful ecosystem that runs in your browser. Swimmers find food, gather with neighbours, and flee roaming hunters. Well-fed adults lay eggs; hatchlings grow, and hungry swimmers leave dormant eggs that can hatch when food returns.

## Play

Once GitHub Pages is enabled, play at **https://caseygoodhew.github.io/little-pond/**.

- **Food growth** changes how quickly food appears.
- **Light** changes sight distance and food growth.
- **Temperature** changes swimming speed and hunger.
- **Drop food** feeds the pond, including dormant eggs when the population is low.
- **Pause / Play** controls the simulation. Reduced-motion preferences start it paused.

Settings are remembered in your browser. Each page load starts a new population. This is a toy model, not a biological prediction.

## Publish with GitHub Pages

In repository **Settings → Pages**, choose **Deploy from a branch**, then **main** and **/ (root)**. Save. The `.nojekyll` file keeps this a plain static site.

## Files

`index.html` is the complete playable page. Open it in a modern browser; no install or build is needed. The editable simulation source is `src/pond.fragment.html`; the published page includes its own styles and a browser-storage wrapper.

The pond began as a ten-minute experiment: what patterns emerge from finding food, staying together, and avoiding danger?
