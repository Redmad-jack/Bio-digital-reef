# Bio-Digital Reef (MVP Scaffold)

PRD-driven project scaffold for the 8-hour sprint:
- Mobile H5 input: `apps/mobile`
- Ocean screen renderer: `apps/ocean`
- Node.js API + WebSocket gateway: `apps/server`
- Shared contracts/types: `packages/shared`

## Quick Start

```bash
npm install
npm run dev
```

## Ports

- API + WebSocket: `http://localhost:8787`
- Mobile H5: `http://localhost:5173`
- Ocean screen: `http://localhost:5174`

## H1-H2 Scope Already Structured

- Node backend with `/api/incubate` + `/healthz`
- WebSocket handshake for `mobile` and `ocean` clients
- Mobile species/color/vibe input skeleton
- Ocean Three.js scene with boids-style movement core and live spawn events

## Environment

Copy `apps/server/.env.example` to `apps/server/.env` and fill in real provider keys later.

## Doubao API (Server Integration)

1. Manual step: create a Doubao/Volcengine Ark API key.
2. Manual step: set `DOUBAO_API_KEY`, `DOUBAO_SEEDANCE_MODEL`, and `DOUBAO_SEEDREAM_MODEL` in `/Users/jackzhang/dc/apps/server/.env`.
3. Start server:

```bash
npm run dev:server
```

4. Create a Seedance video task:

```bash
curl -X POST http://localhost:8787/api/seedance/tasks \
  -H "Content-Type: application/json" \
  -d '{"prompt":"A luminous jellyfish in deep ocean, cinematic, surreal"}'
```

5. Query task result:

```bash
curl http://localhost:8787/api/seedance/tasks/<task_id>
```

6. Generate a Seedream image:

```bash
curl -X POST http://localhost:8787/api/seedream/images \
  -H "Content-Type: application/json" \
  -d '{"prompt":"A luminous jellyfish in deep ocean, cinematic, surreal","size":"1024x1024","responseFormat":"url"}'
```

`Seedance` is for video generation. `Seedream` is for image generation.
