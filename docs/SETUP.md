# Local development

Node.js 22+ and npm required.

```sh
npm install
npm run dev
```

Open http://localhost:3000. Checks: `npm run lint`, `npm run typecheck`, `npm run build`. The scaffold is not production-ready. All routes are placeholders; booking returns 501. No database or authentication is enabled. Admin routes expose only placeholders. Indexing is disabled. Commit a generated package-lock.json after a successful installation and switch CI to npm ci.
