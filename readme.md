# ArchType — Publishing platform

A purpose-built publishing system combining a public editorial website, content management, a REST API and a mobile client under development.

**[Live blog](https://archtype-blog.vercel.app/)** · [Source code](https://github.com/JohanOlberg/blog-monorepo)

## Product capabilities

- Responsive editorial experience with dynamic Bento-style layouts, category discovery, search and empty-result states.
- CMS for authors, categories, users and articles, with rich-text editing.
- API for draft, publish and archive workflows, authentication, role-based permissions and relational persistence.
- React Native / Expo client in development, consuming the same API.

## Technology and implementation

| Application | Stack | Status |
|---|---|---|
| Public blog | React, TypeScript, Vite, TanStack Query | Published |
| CMS | React, TypeScript, Vite, TipTap, TanStack Query | Implemented; ongoing QA |
| REST API | Node.js, Fastify, Prisma, PostgreSQL, JWT, Argon2 | Implemented; deployment and QA evolving |
| Mobile | React Native, Expo, TypeScript | In development |
| Workspace | npm workspaces, Turborepo | Implemented |

## Engineering decisions

- **Monorepo:** maintain related applications together while preserving independent application boundaries, reducing coordination overhead.
- **Feature-oriented API with domain, application, infrastructure and HTTP layers:** isolate publishing rules from frameworks and database details so changes are easier to reason about and test.
- **Relational persistence:** authors, categories, users and posts have explicit relationships; Prisma migrations make schema evolution traceable.
- **JWT and role/permission guards:** distinguish authentication from authorization rather than relying on frontend controls.
- **TanStack Query and dedicated CMS:** separate server-state management from UI concerns and let editorial workflows evolve independently of the public experience.
- **Dynamic layouts:** make the editorial interface feel varied while handling differing content availability and responsive constraints.
- **Shared API for mobile:** avoid duplicating publishing rules across clients.

## Quality and development

Automated tests are present in the blog (accessibility, request errors and search parameters) and CMS (authors page and slug conversion). Vitest is configured for CMS and API; this is not a claim of complete coverage. The repository does not currently document an automated GitHub Actions pipeline.

```sh
npm ci
npm run dev
npm run build
npm run test
```

For API development, configure a local PostgreSQL connection and relevant environment variables before generating the Prisma client and running migrations. Do not use production credentials locally.

## Repository

- [Public website](apps/blog)
- [Content management](apps/cms)
- [REST API](apps/api)
- [Mobile client](apps/mobile)

## Roadmap

Improve deployment reproducibility, test coverage and editorial UX. Multi-tenant publishing and broader mobile capabilities are future directions, not current production features.

See the [delivery roadmap and milestone completion criteria](docs/ROADMAP.md).
