# REPO.md

Fakta, struktur och lokala kommandon för repositoryt. Agentregler finns i `AGENTS.md`.

## Om repositoryt

Klarspråk är en svensk ordreferens som jämför vardaglig och officiell eller juridisk användning av ord. Applikationen är en Cloudflare Worker med D1; den kan köras i Docker eller på Cloudflare.

- Språk och runtime: JavaScript, Node.js ESM, Cloudflare Workers.
- Paket: `plainword`; `package-lock.json` är incheckad.
- Standardbranch: `main`.
- Databasmigreringar: `migrations/`.
- Worker-konfiguration: `wrangler.jsonc`.

## Struktur

| Sökväg | Innehåll |
|---|---|
| `src/` | Worker (`worker.js`, `index.js`), åtkomst (`access.js`) och svarspolicy (`response-policy.js`). |
| `public/` | Webbläsarens HTML, CSS och JavaScript. |
| `migrations/` | D1-schema och migreringar. |
| `docker/`, `Dockerfile`, `compose.yaml` | Containerbygge och körning. |
| `tools/` | Konfiguration, rendering, CSP-hashar, adresser, deploy och dokumentationsbygge. |
| `scripts/` | Produktionsdomänskontroll (`check-production-domain.mjs`). |
| `.githooks/pre-push` | Lokal pre-push-hook som kör `npm test`, deploy-dry-run och adresskontrollen. Aktiveras en gång per klon med `git config core.hooksPath .githooks`. |
| `test/` | Node.js-tester. |
| `docs/`, `zensical.toml` | Dokumentationskällor och konfiguration. |
| `site-docs/` | Genereras av `node tools/docs-site.mjs`. Inte incheckad. |
| `requirements-docs.txt` | Låsta dokumentationsberoenden. |
| `.github/` | CI, CodeQL, dokumentation, CODEOWNERS och Actions Lock. |

## Lokala kontroller

Kör från repositoryts rot:

```sh
npm ci
npm run test:coverage
sh tools/deploy.sh cloudflare.example.env --dry-run
node tools/check-addresses.mjs
```

Dokumentationswebbplatsen byggs genom att först sammanställa källorna och sedan köra Zensical:

```sh
node tools/docs-site.mjs
python3 -m venv .venv-docs
.venv-docs/bin/pip install --require-hashes -r requirements-docs.txt
.venv-docs/bin/zensical build --clean --strict
```

`site/`, `site-docs/`, `.venv-docs/` och lokala miljöfiler är genererade eller lokala artefakter och checkas inte in.

Workflow-filerna (Zizmor):

```sh
python3 -m venv /tmp/zizmor
/tmp/zizmor/bin/pip install --require-hashes -r .github/requirements-zizmor.txt
/tmp/zizmor/bin/zizmor --min-severity=high .github/
```

### Nya tystningsdirektiv

CI stoppar nya direktiv som tystar skannrar eller lintare i en PR (`.github/workflows/ci.yml`, jobbet `no-suppressions`). Samma kontroll lokalt mot `origin/main` (ingen träff betyder godkänt):

```sh
P=$(sed -n "s/.*grep -Ei '\(.*\)' <<<.*/\1/p" .github/workflows/ci.yml)
git fetch origin
git diff -U0 origin/main...HEAD -- . ':!.github/workflows/ci.yml' | grep -Ei "$P" && echo "Fel: nya tystningsdirektiv" || echo "OK"
```

### Skannrar

I merge queue kör `.github/workflows/ci.yml` även Zizmor (granskar workflow-filerna, stoppar vid allvarliga fynd) och CodeQL. `.github/workflows/codeql-schedule.yml` kör CodeQL på `main` varje natt. Skanning som körs på GitHub är inställningar utanför repositoryt och beskrivs inte här.

## Verktygskedja

CI installerar nodejs och npm respektive python3, python3-venv och nodejs från Ubuntu APT utan versionslås.

## Dokumentation

- Byggs med Zensical. Konfiguration och navigation ligger i `zensical.toml`.
- Hela den låsta beroendeuppsättningen ligger i `requirements-docs.txt` med exakt version och hashar för alla paket och installeras med `--require-hashes` i `.venv-docs/`. Blanda den inte med applikationens beroenden.
- Python och stödet för virtuella miljöer kommer från Ubuntu APT. Zensical och Zizmor (se `.github/requirements-zizmor.txt`) är de enda PyPI-undantagen.
- Dokumentationen publiceras till GitHub Pages från `main`.
- Dokumentationskällorna sammanställs först av `node tools/docs-site.mjs` till `site-docs/`.

## Konfiguration och beroenden

- `cloudflare.example.env` är en mall; lägg aldrig riktiga tokens eller kontouppgifter i den.
- `wrangler.jsonc` innehåller Worker-inställningar och platshållare.
- `package-lock.json` styr Node-beroenden. Använd `npm ci` för reproducerbar installation.

## Versioner och beroenden

- Commit-typer: `feat`, `fix`, `docs`, `test`, `refactor`, `ci` och `chore`. `!` eller en `BREAKING CHANGE:`-fotnot markerar en brytande ändring.
- Renovate (`.github/renovate.json`) håller GitHub Actions, npm, Docker, Docker Compose och pip uppdaterade. Alla uppdateringar, även major, mergas automatiskt efter sju dagars karenstid (Docker-digest utan karenstid).
- `.github/workflows/actions.lock` skapas av `gh actions-lock` och redigeras inte för hand.
