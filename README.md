# erpnext-hrms

Build a custom **frappe/erpnext** Docker image with the **[`hrms`](https://github.com/frappe/hrms)**
app (Expense Claim, Employee Advance, Payroll) baked in — **on GitHub Actions**, pushed to GHCR —
so a resource-constrained server never has to run the heavy node/asset build locally.

Complementary to [`shicheng-agents/claude-skills`](https://github.com/shicheng-agents/claude-skills):
that repo is the back-office *skills*; this repo is the HRMS image **build pipeline + install runbook**.

## Why build on CI, not on the server
`hrms` is a separate Frappe app — it is **not** in the stock `frappe/erpnext` image, so it must be
added via a custom image. The image build runs `bench init` + a node/rollup/esbuild **asset build**
that peaks well over 1–2 GB RAM. On a small VPS (e.g. 2 vCPU / 4 GB) that build can **OOM and freeze
the box**. Build it on GitHub's runners instead and just `docker pull` the result.

## Build (GitHub Actions → GHCR)
1. Actions → **build-erpnext-hrms-image** → **Run workflow**. Inputs (defaults target ERPNext v16):
   - `frappe_branch` — **pin to the frappe version already running** on your server. Pinning the core
     keeps this an *additive* change (only hrms is added), **not** a core upgrade.
   - `erpnext_branch` — pin to the running erpnext version.
   - `hrms_branch` — `version-16` for ERPNext v16.
   - `image_tag` — e.g. `v16`.
2. Result: `ghcr.io/shicheng-agents/erpnext-hrms:<tag>`. (Make the GHCR package **public**, or
   `docker login ghcr.io` on the server with a PAT that has `read:packages`.)

The build passes `apps.json` (erpnext + hrms) as a BuildKit **secret** (`--secret id=apps_json`) and
frappe via the `FRAPPE_BRANCH` **build-arg** — matching the current `frappe_docker`
`images/custom/Containerfile` (which uses `RUN --mount=type=secret`, so **buildx/BuildKit is required**).

## Install on the server (docker compose)
```bash
docker pull ghcr.io/shicheng-agents/erpnext-hrms:v16

cp compose.yaml compose.yaml.bak-prehrms                       # backup first
# point every erpnext service image at the new image (one shared image serves backend AND
# the frontend nginx — a backend-only `bench get-app` leaves the UI without hrms JS):
sed -i 's#image: frappe/erpnext:<current-tag>#image: ghcr.io/shicheng-agents/erpnext-hrms:v16#g' compose.yaml

docker compose -f compose.yaml up -d                           # brief recreate
docker compose -f compose.yaml exec backend bench --site <site> install-app hrms
docker compose -f compose.yaml exec backend bench --site <site> migrate
docker compose -f compose.yaml exec backend bench --site <site> clear-cache
```

### Gotchas (from real installs)
- **`install-app hrms` may abort with** `No module named 'frappe.core.doctype.expense_claim_type'`
  mid-sync (transient module resolution). The app still gets registered — **just run `migrate` then
  `clear-cache`**; the full re-sync completes the doctypes and sets their module to `HR`. Do not
  delete doctypes to "fix" it.
- After the recreate, if the UI returns **502** (stale nginx), restart the frontend container.
- If HR pages show JS/asset errors: `bench build --app hrms` → `clear-cache` → hard-refresh.

### Verify
```bash
bench --site <site> list-apps                 # expect: frappe, erpnext, hrms
# Employee Advance / Expense Claim / Expense Claim Type should resolve to module "HR"
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:<port>/api/method/ping   # 200
```

### Rollback
```bash
cp compose.yaml.bak-prehrms compose.yaml && docker compose -f compose.yaml up -d
# hrms only ADDS doctypes; uninstall only if required:
# bench --site <site> uninstall-app hrms
```

## What hrms unlocks (petty cash without fake payables)
- **Employee Advance** = each petty-cash top-up to a custodian (or a director float); paid from
  bank/cash, debits the *Employee Advance* asset account, matches a cash withdrawal on the statement.
- **Expense Claim** = one per custodian per period; each receipt a line (Expense Claim Type → expense
  account), scans attached, **allocated against the open advance** → on submit **Dr expense / Cr
  Employee Advance** (no payable). Bills paid direct from bank/card stay ordinary **Purchase Invoices**.

See the `erpnext` / `bookkeeper` skills in `shicheng-agents/claude-skills` for the surrounding workflow.
