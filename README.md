# DisasterGuard AI

**AI-Powered Disaster Early Warning & Climate Risk Awareness Assistant**

> Predict Early. Warn Early. Act Early. Save Lives.

## Important

This is a **functional proof-of-concept** for education, hackathons, and sustainability presentations.

- Uses **simulated / local data** by default
- Clearly labeled **Prototype / Simulated Risk Analysis**
- **Not** an official emergency warning system

## Run locally

```bash
npm install
npm run dev
```

Build:

```bash
npm run build
npm run preview
```

## Features

- Weighted hazard-specific risk engine (`src/services/riskEngine.js`)
- Explainable contributing factors + reasoning panel
- Early warning + actionable guidance
- Interactive stylized India risk map
- RAG-style local AI assistant with knowledge retrieval
- Prevention what-if simulator
- Full guided demo mode

## Optional external AI

Set `VITE_AI_ENDPOINT` to a backend proxy URL if desired. The UI falls back to the local knowledge base automatically. Never put API keys in frontend code.
