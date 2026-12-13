# Meshy assets for A Carol for the Sun

The nineteen runtime models and the source for the lighthouse masonry were generated privately in Meshy using original reference art made for this game. Meshy 7.5 generated the geometry and Meshy 7 generated the PBR textures. The GLBs in this folder are the game exports. Repeated scenery and small props use lighter geometry, while the lighthouse keeps its detailed 29,938-triangle mesh and 2K textures.

| Game model or surface | Location | Textured Meshy generation ID |
| --- | --- | --- |
| Bronze Bell | Lighthouse entrance and three playable chime racks | `01a26d7e-9a25-703e-8b23-f8ccfe377ada` |
| Brass Beacon Lens | Revolving Fresnel lens in the lantern room | `01a26d7f-002e-7039-a725-9e9adfa838bc` |
| Snowbound Rowboat | Beside the harbor jetty | `01a26d80-504a-70ce-8697-2e53bf6e5bfa` |
| Snowhaven Cottage | Keeper’s cottage and harbor village, also the source for the roof surface | `01a26d85-53fb-744c-be17-c17c71d89f89` |
| Snow-Crowned Evergreen | Spruce trees on the approach and around the village | `01a26d85-0cf0-70b6-bd6d-6e5c92f86be3` |
| Snowlit Lantern | Path, pier and stairwell lighting fixtures | `01a26d85-bc7f-73c8-a9d3-29ab8fcac5ee` |
| Snow-Capped Stones | Shoreline boulders and source for rock, snow, and block surfaces | `01a26d85-968c-7065-b222-67689dab0bc9` |
| Christmas Wreath | Lighthouse and keeper’s cottage doors | `01a26d8a-ce44-75f1-9408-2a779769ea62` |
| Antique Gear Mechanism | Earlier clockwork landing study, retained as a source export | `01a26d8b-0b28-7100-9692-d3032af4bc9b` |
| Frosted Wooden Pier | Harbor jetty and source for the wood surface | `01a26d8b-2f9a-74a7-b617-64e035976d3a` |
| Snowlit Beacon | Tall stone exterior and bronze lantern roof | `01a26e8f-725d-744a-acc7-9fd18cebe6e9` |
| Red Arched Wooden Door | Interactive lighthouse entrance | `01a26e8f-a81d-70f0-bc13-4a62a4424dd3` |
| Antique Wooden Chest | Carved lantern-room carol console | `01a26e8f-9f01-71ca-8587-8d6f15928842` |
| Ancient Brass Relic | The three playable brass console keys | `01a26e8f-b0fd-717a-a325-723107c673b3` |
| Snowy Rustic Fence | Snow-covered fence along the harbor path | `01a26e8f-ba7d-7098-b74d-d2edc0969e35` |
| Gilded Winter Wings | The small fairy guides and their sparkle trails | `01a26e8f-c347-7668-a798-0624f2dace19` |
| Ornate Wooden Mantel | Carved supports for the chime racks and the gear trains | `01a26e8f-cccf-7081-865c-8199e0629265` |
| Gilded Gear Wheel | Rotating brass wheels throughout the tower | `01a26e99-6b82-7519-bfc9-3f41b10c1ecd` |
| Glacial Crystal Crown | Thawing crystal barriers across the spiral stairs | `01a26e99-61dc-704e-bb6b-2c332a2b55d3` |
| Weathered Stone Wall | Source for the tiled lighthouse wall surface | `01a26d8a-9c91-75c1-a5b6-7aa27451ec27` |
| Lighthouse Keeper Glove | First-person hand for the doorbell, chime racks, and carol console | `01a27036-bce7-73bf-852c-eea4daa898fe` |

The material tiles in `surfaces/` are cropped and made repeatable from Meshy exports. The exterior mesh is fitted around authored interior architecture, stairs, floors, and collision. Glass, terrain, utility hardware, puzzle glyphs, lighting and particle effects, and synthesized audio are authored in the game. Reference images and previous artwork are absent from the production bundle.

The `*-distance.glb` meshes reuse the original Meshy textures. The software renderer swaps to these lighter meshes for distant scenery and draws the detailed originals up close.

The source generations are private. The contest draft links the public playable build, with selected Meshy models attached for review. [Someone’s Santa event](https://www.meshy.ai/events/someones-santa)
