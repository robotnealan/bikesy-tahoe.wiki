# Project: Add per-region configuration to the Bikesy repo so that the Tahoe Bike Map and SF Bikesy can share the same source code

## Benefits:
- Bring new features already implemented in Bikesy (i.e. Mapbox GL JS support) to the Tahoe Bike Map
- We hope this will make maintainability easier going forward.

## Recommended way of working

- Pick issues off this list to work on incrementally. Make PRs into upstream Bikesy repo one-at-a-time that incrementally add TahoeBike support, but don't break anything about Bikesy. For example [this PR](https://github.com/brendannee/bikesy/pull/27), which adds a TahoeBike configuration option to the WelcomeModal, but doesn't change Bikesy behavior. This way we can get small PRs merged quickly, rather than letting a megabranch live for a long time until the project is complete.

## Remaining Issues

_Discrepancies between running Bikesy with Tahoe coordinates and running the Tahoe Bike Map_

_Scrappy issue tracker -- Edit this list as we make progress_

### Local Content

- Default zoom should be less, so that we see Truckee.
- About Bikesy link on the left. Should add About Bike Coalition?
- I think we might want some sort of "email us at info@tahoebike.org with feedback about this map" somewhere on the page, instead of the currently broken feedback modal
- Region specific favicon

### Routing

- Addresses must be in SF Bay area, alert says "This tool only works for the San Francisco Bay Area. Change your end address and try again."
- Test to make sure fetching routing directions works in Tahoe. Blocked by the above issue.

### Map Layers
- First PR in progress https://github.com/brendannee/bikesy/pull/40


- Evaluate the version control story for geojson data stored in mapbox studio instead of the git repo. It has been nice to be able to see a diff. Can we still get that, now that we are loading from mapbox studio? Should I set up another process for keeping track of changes?
- Add feature to click markers to see popups
- Further tweaking of layer styles for aesthetic preference, given the new mapbox gl rendering
- Upload Winter GeoJSON layer to Mapbox and get that layer working
- Tweak the aesthetic of the construction icon in the legend



### Bugs

- Print this map generates almost completely blank pages. Maybe mapbox isn't rendering right to print?
- Consider locking the map view to 2D, north up. 
- "Hill Relucance: A reasonable route" doesn't fit in the sidebar width
- Elevation profile doesn't render. Click two points for start and end points to test it
- layers are ordered chronologically. Is this what we want?

### Structure

- Consider partially backing out [this commit](https://github.com/brendannee/bikesy/commit/960a17062127921c885ce0c6acc73fd95c7bd086), checking in regional config files so that we have source control for local configuration, but still don't have secrets checked into the repo. Otherwise the .env configuration might get too big, containing valuable content outside of source control.
  - Started here: https://github.com/robotnealan/bikesy-tahoe/pull/1

### Analytics

- Look up what were we using "keen" for. We're deleting the API key and should figure out if there is functionality we are missing
- Relatedly, what sort of analytics were we getting from the old map and are we still getting them?

## Misc

- Upgrade mapbox-gl-js (loaded by script tag from index.js) from 1.10.1 to latest 2.7.0
- Consider what to do with all the "extra" web content in the pages directory. Not relevant to Tahoe
- Move the map zoom toggle widget to the top left. 
