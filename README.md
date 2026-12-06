# Genome-X — Genome Sequence & Variant Analysis Workstation

Genome-X is a research-oriented genomic analysis application for exploring DNA sequence alignment, variant visualization, codon translation, and CRISPR-Cas9 guide-design simulations. It combines an interactive React interface with a server-side Gemini integration and Firebase services.

> **Research software notice:** Genome-X is not a medical device and does not provide a clinical diagnosis. Variant annotations, pathogenicity displays, confidence values, and CRISPR predictions must be independently validated against authoritative databases, laboratory evidence, and qualified professional review. Do not upload identifiable patient data to an unapproved environment.

## Features

- **Pairwise sequence visualization:** Compare reference and sample sequences, inspect substitutions and indels, and explore base-level details.
- **Variant mapping:** Explore variant positions and the application's pathogenicity/category visualizations.
- **AI-assisted interpretation:** Request structured molecular explanations through Gemini, with an offline fallback when the API is unavailable or quota-limited.
- **CRISPR guide exploration:** Inspect candidate sgRNAs, PAM checks, GC content, and simulated design metrics.
- **Curated examples:** Explore presets covering BRCA1, HBB, CFTR, SARS-CoV-2 Spike, FAM178B, and EPAS1.

## Technology

- Frontend: React, TypeScript, Vite, Tailwind CSS
- Visualization: D3.js and Recharts
- Backend: Express, TypeScript, tsx, and esbuild
- AI: Google GenAI SDK
- Persistence and authentication: Firebase

## Run locally

**Prerequisites:** Node.js and npm.

```bash
git clone https://github.com/nachikethjo-jpg/Genome-X.git
cd Genome-X
npm install
npm run dev
```

Server-side AI and Firebase features require their corresponding project configuration. Keep credentials in local environment files or your deployment provider's secret manager. Never commit API keys, service-account files, or user data.

Available scripts:

```bash
npm run dev
npm run lint
npm run build
npm start
```

## Responsible use and validation

- Treat AI-generated interpretations as hypotheses, not authoritative classifications.
- Confirm variant nomenclature, transcript choice, genome build, and evidence independently.
- Do not interpret simulated confidence or CRISPR scores as experimentally validated performance.
- Use synthetic or de-identified data for demonstrations.
- Follow applicable institutional, privacy, and biosafety requirements.

## Contributing

Issues and pull requests are welcome. Include a concise problem description, reproducible steps, expected versus actual behavior, and relevant screenshots or test output. For scientific claims, include primary sources or database identifiers.

## Project status

This repository is an actively developed prototype. Check Issues and commit history for current work. Contributions that improve reproducibility, validation, documentation, accessibility, and test coverage are especially useful.

## License

No license is currently specified. Unless a license is added, standard copyright applies and reuse permissions are not granted by default.
