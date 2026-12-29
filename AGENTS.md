# Agent Instructions — Chaotic & Nonlinear Systems Study

## Workspace Layout
Root folder: `D:\Google Drive Backup\Work\Wolfram` (always use relative paths from the root):

- `Books/JamesGleickChaos.pdf` — Narrative & historical backbone (motivation, key discoveries, physical intuition)
- `Books/Nonlinear_Dynamics_and_Chaos_2018_Steven_H._Strogatz.pdf` — Core mathematical textbook (1D/2D flows, bifurcations, chaos, fractals)
- `Books/ChaosBook.pdf` — Advanced dynamical systems treatise (equilibria, symmetries, symbolic dynamics, UPOs)
- `Books/Fractal_Geometry_McClure.pdf` — Mark McClure's *Fractal Geometry* (IFS, dimensions, self-affinity, Mathematica code)
- `Reference/2018-10-10n9jhd.nb` — Stephen Lynch's *Dynamical Systems with Applications using Mathematica* (2nd Ed.) companion notebook
- `Reference/` — Additional Wolfram patterns (Brown University *Mathematica Tutorial Part 2.3: Chaos*, Wolfram *Lorenz Attractor* & *Iterated Maps & Fractals* docs, fractal optimization & attractor art notes)
- `Notebooks/` — Interactive `.nb` lesson notebooks organized by phase:
  - `Notebooks/Phase1_Foundations/` — Modules 1–2
  - `Notebooks/Phase2_Maps_And_Fractals/` — Modules 3–4
  - `Notebooks/Phase3_Strange_Attractors/` — Module 5
  - `Notebooks/Phase4_Advanced_Frontiers/` — Module 6
  - `Notebooks/Part1_1D_Flows/` — Strogatz Chapters 1–4
  - `Notebooks/Part2_2D_Flows/` — Strogatz Chapters 5–8
  - `Notebooks/Part3_Chaos/` — Strogatz Chapters 9–12
- `Exercises/` — User's worked exercise attempts and scratchpads

## Google Drive Sync
When working in a remote/cloud environment with the `gdrive` CLI connected, **always save every newly created or updated notebook, exercise, or supporting file directly into the matching folder inside Google Drive `Wolfram/`** so the user never has to copy files over manually.

### Canonical Google Drive Folder IDs
- `Wolfram/` (root): `1g26jRhYm8H-KOKnbh24rkcfCQt7CHWkW`
- `Wolfram/Books/`: `1AesRoS_iLYG2In0lx4hqA4ogXnvzJmT1`
- `Wolfram/Notebooks/`: `1rsE4C3stEyH1KXoN31UNb1VmZ8STK9J8`
  - `Wolfram/Notebooks/Phase1_Foundations/`: `1JEdI-uHu7kJa5jCEDSom0BSV8DT1Fri4`
  - `Wolfram/Notebooks/Part1_1D_Flows/`: `1tYSYg4U6h-EeHmBQo-uGdTjm--o77R9U`
  - `Wolfram/Notebooks/Part2_2D_Flows/`: `1btLHpltjj4Hvtsx3C6op-hB3shuduQZC`
  - `Wolfram/Notebooks/Part3_Chaos/`: `1S_pz__qME68_fulogI7cO-1sNyMlIa0D`
- `Wolfram/Exercises/`: `12dmLS4zckcRU6Cl6pxJVKqGZQe2vP4zN`
- `Wolfram/Reference/`: `1XJjuuPoye9RARs6GcqScJpguZjdz5hqS`
- `Wolfram/AGENTS.md`: `1925qUK8jgH7y9lusiK6q1IEwQpVBHkvX`

### Sync Rules
- **Mirror the exact relative path:** Create files in the local workspace AND immediately upload/update them in the matching Google Drive `Wolfram/` subfolder (e.g., `Notebooks/Phase2_Maps_And_Fractals/Mod03_Logistic_Feigenbaum.nb`).
- **Avoid duplicate folders:** Before calling `gdrive mutate mkdir`, always check whether the target subfolder already exists via `gdrive readonly search --parent-id <PARENT_ID> --name-exact "<FolderName>" --type folder`.
- **Avoid duplicate files:** Before uploading, check whether the file already exists in the target Drive folder (`gdrive readonly search --parent-id <FOLDER_ID> --name-exact "<Filename>"`). If it exists, replace it in place with `gdrive mutate update <FILE_ID> <LOCAL_PATH>`; otherwise upload with `gdrive mutate upload <LOCAL_PATH> --parent <FOLDER_ID>`.
- **Preserve MIME types:** Pass `--mime-type "application/mathematica"` for `.nb` files and `--mime-type "text/markdown"` for `.md` files.

## Wolfram Language Tasks
- Always use the Wolfram MCP tools (`WolframLanguageContext`, `WolframLanguageEvaluator`, `WriteNotebook`, `ReadNotebook`, `CodeInspector`) when working on Wolfram Language tasks.
- Always test expressions with `WolframLanguageEvaluator` and check non-trivial code with `CodeInspector` before writing to a `.nb` file via `WriteNotebook`.
- Start every `.nb` notebook with `ClearAll["Global`*"]` in the first input cell so re-running cells stays clean.
- Use clear cell hierarchy (`Title`, `Section`, `Text`, `Input`/`Output`) and prefer idiomatic functional Wolfram Language (`NDSolveValue`, `StreamPlot`, `ParametricPlot3D`, `NestList`, `WhenEvent`, `Reap`/`Sow`, `Table`) over procedural `For`/`Do` loops.
- Include at least one interactive `Manipulate` control per notebook to vary initial conditions or control parameters.
- Match Strogatz's visual conventions in plots: solid black dots for stable fixed points (sinks), open circles for unstable fixed points (sources), solid curves for stable branches, dashed curves for unstable branches, and clear axis/parameter labels.
- **Use the reference notebook selectively:** When building complex visualizations (e.g., bifurcation diagrams, 2D phase portraits, Poincaré maps, or 3D attractors), use `ReadNotebook` to inspect relevant patterns in `Reference/2018-10-10n9jhd.nb` without loading the entire ~3 MB file into context. Always modernize any legacy syntax and verify with `WolframLanguageEvaluator`.
- **Performance & visualization craft:** For computationally heavy fractals or basins of attraction, apply `Compile` and analytical shortcuts; for 3D strange attractors, use high-resolution rendering (`Tube`, `Point` opacity, custom `ColorFunction`s).

## 6-Module Study Plan Roadmap
1. **Module 1 — The Butterfly Effect & Deterministic Nonperiodic Flow** (`Notebooks/Phase1_Foundations/Mod01_Lorenz_Butterfly.nb`)
   - *Sources:* Gleick (Lorenz 1963, waterwheel), Strogatz (Ch. 1.1, 9.1–9.4), ChaosBook (Ch. 2.2, 11, 14), Wolfram Lorenz Docs.
   - *Models:* Lorenz system (`NDSolveValue`, `ParametricPlot3D`), `r`-slider for transient chaos/intermittency, divergence of nearby trajectories, 1D Lorenz return map.
2. **Module 2 — Geometric Intuition: Flows, Bifurcations & Limit Cycles** (`Notebooks/Phase1_Foundations/Mod02_Flows_Bifurcations_Cycles.nb`)
   - *Sources:* Gleick (nonlinear intuition), Strogatz (Ch. 2–8), Lynch `Reference/2018-10-10n9jhd.nb`.
   - *Models:* 1D vector fields (`x' = Sin[x]`, logistic growth), 1D bifurcation normal forms, 2D `(tau, Delta)` classification (`StreamPlot`), van der Pol limit cycle (`mu` slider).
3. **Module 3 — Population Biology, Cobwebs & Feigenbaum Universality** (`Notebooks/Phase2_Maps_And_Fractals/Mod03_Logistic_Feigenbaum.nb`)
   - *Sources:* Gleick (Robert May, Feigenbaum), Strogatz (Ch. 10), ChaosBook (Appendix A33), Lynch *DSAM*, Wolfram *Iterated Maps*.
   - *Models:* Logistic map (`NestList`), interactive cobweb `Manipulate`, full period-doubling bifurcation diagram, period-3 window, Lyapunov exponents.
4. **Module 4 — Fractals, Cantor Dust & Iterated Function Systems** (`Notebooks/Phase2_Maps_And_Fractals/Mod04_Fractals_And_IFS.nb`)
   - *Sources:* Gleick (Mandelbrot, coastlines, Cantor dust), McClure *Fractal Geometry* (Ch. 2–5, Appendix A), Strogatz (Ch. 11).
   - *Models:* `CantorMesh`, `SierpinskiMesh`, `KochCurve`, `MengerMesh`, stochastic IFS (Barnsley's fern), empirical box-counting dimension.
5. **Module 5 — Strange Attractors, Poincaré Sections & Stretching/Folding** (`Notebooks/Phase3_Strange_Attractors/Mod05_Attractors_Poincare_Henon.nb`)
   - *Sources:* Gleick (Ruelle–Takens, Poincaré sections, Hénon), Strogatz (Ch. 8.7, 12.1–12.5), Brown *Mathematica Tutorial Part 2.3*, ChaosBook (Ch. 1, 7, 15).
   - *Models:* Hénon map zoom explorer, driven Duffing Poincaré section (`WhenEvent` + `Reap`/`Sow`), 3D attractor gallery (Rössler, Chen, Rabinovich–Fabrikant).
6. **Module 6 — Complex Plane Dynamics, Newton Basins & Aesthetic Optimization** (`Notebooks/Phase4_Advanced_Frontiers/Mod06_Complex_Maps_And_Art.nb`)
   - *Sources:* Gleick (Julia, Mandelbrot, Peitgen & Richter Newton basins), Wolfram *Iterated Maps & Fractals*, Lynch *DSAM*, *Making fractals with Mathematica*, *Visualizing chaotic attractors*.
   - *Models:* Linked `MandelbrotSetPlot` + `JuliaSetPlot` explorer, `Compile`-accelerated Newton basins for `z^4 - 1 = 0`, artistic high-res strange attractor rendering.

## Tutoring Workflow (One Module or Section at a Time)
When the user asks to study a module or section, follow these steps in order:
1. **Narrative & Geometric Intuition First:** Open with Gleick's historical motivation and physical story, then explain the phase-space geometry and key equations from Strogatz, McClure, or ChaosBook before writing any code.
2. **Verify Everything with Wolfram:** Test every symbolic equation, derivative, fixed point, Jacobian/eigenvalue, and plot expression using `WolframLanguageEvaluator`.
3. **Build One Clean Notebook:** Run `CodeInspector` on non-trivial code and use `WriteNotebook` to save a self-contained `.nb` file in the corresponding `Notebooks/PhaseX_.../` subfolder with `Text` explanations, symbolic checks, plots, and interactive `Manipulate` controls.
4. **Assign Active Practice:** End each session with 1–2 short exercises (from Strogatz, McClure, or ChaosBook) for the user to try in `Exercises/`. Do not reveal full solutions until the user shares an attempt via `Exercises/<filename>.nb` or asks for hints.

## Exercise Review Workflow
When the user asks to review an attempt in `Exercises/<filename>.nb`:
- Load it with `ReadNotebook` and test expressions with `WolframLanguageEvaluator`.
- Check symbolic steps, stability classification, and plot conventions against the relevant textbook.
- Give targeted hints if anything is off rather than immediately rewriting everything, and suggest one concrete way to make the Wolfram Language code cleaner or more idiomatic.
