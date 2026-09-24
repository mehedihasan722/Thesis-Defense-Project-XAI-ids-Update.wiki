# Interactive thesis website

Implemented in [repository commit 9f36d52](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/commit/9f36d52). Public Pages deployment is not enabled and awaits explicit approval, tracked in [issue #12](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/issues/12).

[Source and local run instructions](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/website/README.md) · [Production browser verification](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/website/verification/browser-checks.json) · [Exact ThreeUI source manifest](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/website/threeui-source.json)

The website uses the exact requested SylvaLivingWorldScene living-green variant and bundled Three.js r149. All four registered source hashes match; authored shaders, geometry and interaction behavior remain unchanged.

Interactive charts expose saved values on hover, keyboard focus or tap. Values can be pinned, inspected in tables and downloaded as unrounded CSV. All 23 added scientific figures have corresponding interactive presets; the searchable library retains all 41 original/added figures with zoom and separate downloads. The complete 109-page thesis PDF is included.

Production Edge testing passed for rendering, pointer response, pause/play, data values and export, all presets, search/zoom, PDF access, mobile overflow/tap and reduced-motion charts. Fonts are self-hosted with provenance and licenses. No raw datasets, credentials or model weights are included; no experiment was rerun.

To preview locally, follow the website README. The development server normally uses port 4173 and the built production preview uses port 4174. These local URLs are not public hosting.

The automatic approval review blocked creation of a persistent public deployment workflow because that specific destination was not explicitly authorized. Website source is published to the already-authorized repository; public Pages hosting is a separate pending action.
