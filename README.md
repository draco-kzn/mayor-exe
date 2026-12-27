# MAYOR.EXE

**[Play in your browser](https://draco-kzn.github.io/mayor-exe/)** · No login, install or API key required.

You have 50 quarters to turn Port Azure into the region’s most prosperous city. Build your own city, design an AI mayor or watch three different agents tackle the same crisis.

[![Port Azure on the first turn](port-azure.png)](https://draco-kzn.github.io/mayor-exe/)

## Take your first turn

Choose **Build → Farm**, then select a fertile plot with a gold outline. Check the road cost and click **End turn**. A factory can create jobs, but it takes two quarters to come online. Can your power grid keep up?

- **Play** lets you manage taxation, utilities, research, construction and regional trade across four competing islands.
- **Mayor AI** lets you allocate a 15-point budget between memory, planning, reflection and tools. Approve actions as co-pilot or let the agent run.
- **AI Arena → 60s demo** replays a real match on seed 4218. In **Agent Lab**, replace Reactive’s turn 49 order and see how the final rankings change.
- **League → Tiny Machine → Enter AI** challenges you to win with eight points or fewer. Try the five-point preset and improve it.
- **Highlights** turns a match into replay cards, short video clips and editable posts. **Research** runs controlled comparisons across seeds.

## How it works

The public game uses local heuristic agents. It runs in the browser and keeps saves and league standings on that device. Use **League → Save replay** to move a match between devices. There is no public multiplayer server. The source includes an optional local model adapter.

## Source

[Download the TypeScript project, tests and reproducible experiment data](mayor-exe-source.zip) · [Third-party notices](THIRD-PARTY-NOTICES.txt)

## Run from source

Use Node.js 22.12 or later. From the project directory run the following commands.

```sh
npm ci
npm run dev
```

Open the URL printed by Vite. Use `npm test` for the automated suite, `npm run report` for 36 isolated triplets, `npm run league` for the Tiny Machine experiment and `npm run build` for the static site and self-contained offline file.

For optional live decisions, copy `.env.example` to `.env` on your own computer. Set `LLM_API_KEY`, `LLM_MODEL` and the compatible `LLM_BASE_URL`. Restart the local server, open model settings and choose Live LLM. Provider usage may incur charges. Keep secrets out of public files and prompts.
