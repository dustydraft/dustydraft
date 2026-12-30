[![DustyDraft — Development Studio & Intelligence Lab. Research. Develop. Apply.](./atlas.png)](https://dustydraft.com/)

**[한국어](./README.ko.md)** · [Studio](https://dustydraft.com/) · [Research](https://dustydraft.com/lab) · [YouTube](https://www.youtube.com/@dustydraft) · [Contact](mailto:contact@dustydraft.com)

**DustyDraft is an independent software studio in Seoul.** We build tools that monitor public records, turn data into videos and help people explore product catalogs. We use these tools in our own brands and adapt them for client projects.

## AssetPicker

[AssetPicker](https://www.youtube.com/@assetpicker) covers the Korean real estate market. Each of its three video series starts with a different source, so each has its own production workflow.

| Series | From source to screen |
| --- | --- |
| [AP Daily](https://github.com/dustydraft/assetpicker/tree/main/app/daily) | We collect news via RSS and use the OpenAI Responses API and text-to-speech to prepare narrated briefings. |
| [Development Update](https://github.com/dustydraft/assetpicker/tree/main/app/development) | We standardize notices from three government portals, check for duplicates and rank updates by date and relevance. |
| [Market Reader](https://github.com/dustydraft/market-reader-mvp) | We render exchange rates and lending rates from the Export-Import Bank of Korea with Playwright, then assemble the video with FFmpeg. |

**Adding subtitles after publication.** Our [YouTube uploader](https://github.com/dustydraft/assetpicker/blob/main/app/youtube/captions.py) recognizes SRT files in 19 languages. It checks existing caption tracks first, so an editor can add a translation without uploading the same track twice.

## Products

- **[Dustie Alpha](https://dustydraft.com/brands/dustie)** brings property search, document questions and financial scenarios into one workspace.
- **[Exotic Lounge](https://exoticordinary.com/lounge)** helps listeners find music for a setting. Its [matching logic](https://github.com/dustydraft/exotic/blob/main/public/lounge-finder/index.html) considers space, weather, mood, time of day and genre. The [December 2026 catalog](https://github.com/dustydraft/exotic/blob/a2b9ed61d2ad29428e9af17af26fe354dd19c78f/public/lounge-finder/catalog.js) groups 151 video versions under 108 entries.
- **[Exotic Ordinary Studio](https://exoticordinary.com/studio)** turns jewelry selections into a custom order sheet. The [Next.js form](https://github.com/dustydraft/exotic/blob/main/app/studio/page.tsx) asks for ring size or chain length depending on the piece.
- **[Gem Match & Gem Atelier](https://dustydraft.com/games)** explore two sides of jewelry making through a gem puzzle and a mobile workshop game.

## DustyDraft Lab

**[Atlas](https://dustydraft.com/atlas) · Interactive concept study**  
The banner above uses our [Atlas equations](https://github.com/dustydraft/dustydraft-site/blob/main/components/atlas/model.ts). A logarithmic spiral forms the reference curve. Three Fourier components reshape it to illustrate how cycles of different lengths interact. The curves are illustrative and use no market observations.

**[Asset Provenance API](https://github.com/dustydraft/asset-provenance-api) · Experimental API**  
How can a researcher trace a parcel record back to its source? The [FastAPI endpoint](https://github.com/dustydraft/asset-provenance-api/blob/main/app/routers/public.py) links records, events and evidence in one response. Version 0.11 uses synthetic demonstration data.

## Work with us

[Manufacturing content](https://dustydraft.com/pr) · [Data monitoring](https://dustydraft.com/services/data-collection) · [Multilingual publishing](https://dustydraft.com/services/multilingual-content)

Tell us what you collect, how often it changes and what you need to deliver.

[Business inquiries](mailto:contact@dustydraft.com) · [Research collaborations](mailto:lab@dustydraft.com) · [Developer · SoYoung Jang](https://github.com/theplaceyoung)
