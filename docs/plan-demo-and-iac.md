# Plan: demo scope and infrastructure as code

> **Status:** agreed 2026-12-17, work not started. This is the working plan. Update the checklist as phases finish, and move each decision into an ADR when its phase lands.
>
> Written so a new session (or a new reader) can pick it up without the conversation that produced it.

## Goal

smol-tube stops being "an app I might use" and becomes a **demo that a recruiter or an engineer can review**: it shows what the product could be, and shows how I run its infrastructure.

- I've never used the app in the months it has existed, and I don't plan to. It's a single-user test deployment, and there are no plans to open it up.
- What matters is the repository: clear docs, honest limitations, a pipeline that works, and **all infrastructure defined as code**, with no manual AWS console setup left.
- Keep it simple. Nothing that looks like over-engineering for a demo of this size.

## Decisions

| Topic           | Decision                                                                                                                                                                                                                 |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| IaC tool        | **OpenTofu** for everything: backend, S3, CloudFront, ACM, SSM, the GitHub OIDC role. Replaces AWS SAM. Chosen over Terraform because it's free software and installs in the Nix shell without enabling unfree packages. |
| Dev environment | A separate **`dev` stack in AWS**, from the same code as `prod` with an environment variable. No local WebSocket server and no emulator (`sam local` can't run WebSocket APIs).                                          |
| Local sockets   | **Dropped.** The local runner proposed in [ADR 0007](adr/0007-local-runner-for-lambda-handlers.md) is not going to be built.                                                                                             |
| Socket.IO       | **Deleted entirely** (`packages/backend/socketio/`), with nothing ported to Lambda and no legacy tag or branch. Git history still has it.                                                                                |
| Lost features   | Moderation, roles and skip votes only existed in the Socket.IO adapter. They move to the roadmap as "not in AWS yet".                                                                                                    |
| Migration       | **Recreate everything with OpenTofu, then switch the DNS.** Existing hand-made resources are not imported. They're deleted at the end.                                                                                   |
| Downtime        | Accepted. The live site (`tube.smol-ivan.xyz`) can be down for as long as it takes.                                                                                                                                      |
| Known shortcuts | The hardcoded admin password and the open `$connect` stay as **documented limitations**. They are not fixed as part of this plan.                                                                                        |

## Phases

Each phase should leave `main` working and `pnpm verify` green.

### 1. Cleanup

- [ ] Delete `packages/backend/socketio/` and what only it used: the `dev`, `dev:back`, `dev:socket` and `start:socket` scripts, `socket.io`, `express` and `dotenv` if nothing else needs them, the in-memory repositories if nothing else needs them (see phase 3), `.env.example` entries, `seed.ts`.
- [ ] Update `docs/local-development.md`, the README ("Running it", "Local development", "Planned next") and `docs/architecture.md` ("two adapters") so they no longer describe a local server.
- [ ] Mark [ADR 0007](adr/0007-local-runner-for-lambda-handlers.md) as **Superseded**, and update the ADR index and [ADR 0002](adr/0002-pure-domain-and-adapters.md) where it mentions the Socket.IO adapter.
- [ ] Add the dropped features (moderation, roles, skip votes) to the README roadmap.

### 2. OpenTofu foundations

- [ ] Add `opentofu` to the Nix dev shell (`flake.nix`).
- [ ] Create `infra/` with a flat layout: providers, variables, outputs, one file per area. No module hierarchy until something repeats.
- [ ] Remote state in S3 with locking. Create the state bucket as a documented bootstrap step, since it can't live in the state it holds.
- [ ] Environments through variable files (`dev.tfvars`, `prod.tfvars`) and an `env` variable that names every resource.

### 3. Backend in OpenTofu

- [ ] Port `template.yml` (see [infrastructure](infrastructure.md)): three DynamoDB tables with the `RoomIndex` GSI and TTL, the WebSocket API and its `prod`/`dev` stage, the 11 Lambda functions with their routes, integrations and permissions (one `for_each` over the handler list), and the IAM roles.
- [ ] The SSM parameter for the YouTube key, created as code.
- [ ] Zip `packages/backend/dist/` with `archive_file`. The esbuild step stays outside OpenTofu.
- [ ] Upgrade the Lambda runtime from `nodejs20.x` (past end of life) while porting.
- [ ] Deploy `dev` first and point a local frontend build at it (`PUBLIC_SOCKET_URL`).

### 4. Frontend hosting in OpenTofu

- [ ] Private S3 bucket (Block Public Access on), CloudFront distribution with OAC, bucket policy limited to that distribution, ACM certificate in `us-east-1`.
- [ ] DNS stays in Namecheap (ACM validation records and the `tube` CNAME). Document the records. Moving to Route 53 is optional and not planned.

### 5. CI/CD

- [ ] Replace the long-lived IAM user keys with a **GitHub OIDC role**, defined in OpenTofu.
- [ ] Pull requests run `tofu fmt -check`, `validate` and `plan`. A merge to `main` runs `apply`.
- [ ] Fix the known pipeline gaps while rewriting: the workflows' path filters (`template.yaml` vs `template.yml`, missing `packages/domain/**`), pnpm and Node versions that don't match the repo, and `pnpm install` without `--frozen-lockfile`.
- [ ] The frontend build reads the WebSocket URL and bucket/distribution names from OpenTofu outputs or repository variables, not from hardcoded values.

### 6. Cutover

- [ ] Create `prod` from scratch with OpenTofu and test it under its `cloudfront.net` domain.
- [ ] Switch the Namecheap `tube` CNAME to the new distribution.
- [ ] Delete the hand-made resources (old bucket, distribution, certificate, IAM user and keys) and the old SAM stack `smol-tube-backend`.

### 7. Documentation

- [ ] Write an ADR for OpenTofu, and mark [ADR 0004](adr/0004-aws-sam-for-iac.md) as **Superseded**.
- [ ] Rewrite `docs/infrastructure.md` and `docs/ci-cd.md` (resources are no longer "created by hand").
- [ ] Update the README stack, layout, deploy and roadmap sections.
- [ ] Remove `template.yml` and `samconfig.toml`.

## Open questions

- State backend naming and region, and whether to use S3's native lockfile or a DynamoDB lock table.
- Whether to make the Lambda handlers' repositories injectable (`lambda/state.ts` builds the DynamoDB repositories at import time) and add handler tests. It isn't needed for the IaC work, but it's the way to test handlers without deploying.
- Which Node version to standardize on. Today the Nix shell uses Node 24, CI uses Node 22, and the frontend requires `>=22.12`.
- Whether the `dev` stack gets its own domain or is used only through its default URLs. Default URLs are enough for now.

## Working in this repo

- The dev shell is Nix: run tools through `nix develop path:.` (direnv does it automatically if enabled).
- `pnpm lint` is Prettier for the whole repo plus each package's typecheck. `pnpm verify` is lint, tests and build, the same as the PR workflow. Don't use `pnpm ci`: in pnpm 11 it's a built-in command.
- A git pre-commit hook (`.githooks/pre-commit`, enabled by `pnpm install`) runs `pnpm lint`.
- Docs are in English. Keep them honest about limitations.
