# DigitalOcean deployment

## Paused — 11 December 2026: droplet deleted, restorable from a snapshot

**Owner, 11 December 2026:** "pause trainsyou billing on digitalocean for now", then "shut it down", then "we can get the ip later". The owner approved removing the DNS records and deleting the droplet, each as a separate command.

**What was done (UTC):**
- **07:22:** graceful shutdown of droplet `gymmembership-8fc22b34edcc` (`604067976`). Just before, it served `04ecf36`.
- **07:23–07:35:** snapshot `trainsyou-pause-2026-12-11`: image `258920265`, 44.11 GB, blr1, minimum disk 80 GB.
- **08:12:** removed A records `@`, `*` and `www` (ids `1833709320`, `1833709324`, `1833709327`; all `64.227.151.196`, TTL 1800) from the DigitalOcean zone `trainsyou.com`. Kept: the zone, its NS/SOA records and the `_acme-challenge` TXT records. 101domain delegates the domain to `ns1-3.digitalocean.com`, so deleting the zone would let anyone claim it.
- **08:43:** public DNS (Google and Cloudflare DoH) returned no A record for the apex, `www` or a random label, and the snapshot was available.
- **11:55:21:** droplet `604067976` destroyed with a plain `DELETE /v2/droplets/604067976`, not the associated-resources variant. A GET now returns 404. The snapshot remains.

**What remains:**
- Project `GymMembership`, now holding only the domain.
- DNS zone `trainsyou.com`, which is free.
- Snapshot `258920265`, about USD 2.65/month at USD 0.06 per GB.

The old IP `64.227.151.196` has gone back to DigitalOcean's pool and cannot be recovered. The snapshot is the only copy of the platform's data: PostgreSQL, uploads, Caddy certificates, `owner.json` and controller state. It has not been test-restored.

**While paused:**
- trainsyou.com and every subdomain do not resolve.
- These fail: Stripe webhook deliveries; OAuth callbacks (Google, Apple, WHOOP, Amazfit/Zepp, Meta, music); Meta's privacy and data-deletion URLs.
- `verify-release.yml` fails after every push to `main`, because production is unreachable.
- The owner should remove `64.227.151.196` from the Namecheap API whitelist. There is no Namecheap credential here, and this public repo names the API user.
- Coach custom domains cannot be fixed from here if they have an A record to the old IP or a CNAME to `gymmembership.64.227.151.196.sslip.io`. Their list is inside the snapshot.

**Restore (each write needs the owner's go-ahead):**
1. **Check the snapshot:** `GET /v2/images/258920265` should show status available, region blr1 and minimum disk 80.
2. **Create the droplet:** `POST /v2/droplets` with `{"name":"gymmembership-8fc22b34edcc","region":"blr1","size":"s-2vcpu-4gb","image":258920265,"vpc_uuid":"1f823dd5-8213-47a5-9b32-1ad5a2683b47","ipv6":false,"monitoring":true,"backups":false,"ssh_keys":[59625985]}`.
   - Keep the exact name, because `host.py` checks the hostname.
   - Send no `user_data`.
3. **Wait** for the create action to finish. Note the new public IPv4 (NEW_IP) and droplet id (NEW_ID).
4. **Project:** `POST /v2/projects/0edd5213-c97c-4d27-9429-ddc878854ddc/resources` with `do:droplet:NEW_ID`.
5. **DNS:** create A records `@`, `*` and `www` pointing at NEW_IP (TTL 1800) with `POST /v2/domains/trainsyou.com/records`. Add no AAAA records.
6. **Controller identity:** once DNS points at NEW_IP, open the Droplet Console as root.
   - Set `droplet_id` in `/opt/gymmembership/owner.json` to NEW_ID, keeping mode 600.
   - Run `systemctl start gymmembership-deploy.service` and check its journal.
   - Without this, the controller stops with "This is not the owned GymMembership server".
7. **Deploy timer:** the five-minute timer deploys the current `main` SHA that has a successful `check.yml` push run.
   - If `main` has moved past `04ecf36`, it takes a local SQL dump and then migrates.
   - To inspect the old state first, run the "pause deploys" host action.
8. **Check the site:** `https://trainsyou.com/api/v1/ready` should return 200 with the `X-GymMembership-Release` header.
9. **Follow-ups:**
   - Run the "Remove old-address redirects" host action; the sslip.io name has the old IP built in.
   - Whitelist NEW_IP at Namecheap and in Super admin.
   - Fix coach domains that have A records to the old IP.
   - Record NEW_ID here and in the handoff.
   - Compute billing restarts at USD 24/month. Delete the snapshot when it is no longer needed.

The owner authorized new infrastructure on 25 September 2026 at 12:35 Asia/Dubai. At 13:24 they chose a single-server start, deferred a dedicated VPC and cloud firewall, and required the new project to be named **GymMembership**. Existing projects and resources remain outside the write scope. This authorization persists; do not repeat permission, installation or network-toggle requests.

## Resource boundary

- Create a new project named exactly `GymMembership`, a new SSH key and a new Droplet. If an unrelated project already has that name, stop for reconciliation; never adopt it.
- Keep a durable manifest of IDs returned by successful create responses. Subsequent writes must use those owned IDs. Names and tags alone do not establish ownership.
- Assign only the new Droplet to the new project. Never modify an existing project, its membership, its default status, or an existing Droplet, key, database, volume, bucket, firewall or domain.
- Use DigitalOcean's default networking for this initial host without changing the network. A dedicated VPC and cloud firewall are expressly deferred. The database, API and worker must not publish host ports; web binds to loopback behind HTTPS.
- Read only metadata needed to check access, availability, cost, collisions and this deployment's state. Never import unrelated customer data, secrets or backups.
- Checkpoint an attempted create before sending it. An ambiguous outcome blocks another create until reconciled. Retain successful response IDs even if later setup fails; reruns resume those resources instead of creating duplicates.

## Prepared footprint

`infra/digitalocean/launch.json` selects Bangalore (`blr1`), Ubuntu 24.04 and `s-2vcpu-4gb`: 2 vCPU, 4 GB RAM and 80 GB local disk. The authenticated DigitalOcean size listing on 25 September quoted **USD 24/month for compute**. The provisioner checks availability and rejects a compute quote above USD 24 before creating resources. This is not an all-inclusive bill or a purchase record.

The host runs the existing Next.js web, Fastify API, PostgreSQL 17.6, migration job and worker with Docker Compose, plus Caddy for HTTPS. Fresh database administrator/runtime passwords and an account-encryption key are generated on the new host. Runtime secrets remain in `/opt/gymmembership/runtime.env` with private file permissions. The provisioner's DigitalOcean token and GitHub token are never placed in cloud-init, an image or the application's environment.

The planned temporary URL is `https://gymmembership.<new-public-ip>.sslip.io`. It is an intended address format; an actual URL is reported only after creation. Caddy certificate issuance and external HTTPS readiness still require live verification.

## Setup and automatic Git deployment

The implementation is in `infra/digitalocean/` and `.github/workflows/gymmembership.yml`. Code 224b893 passed all 37 deployment checks on GitHub, including real Docker Compose configuration, ownership/retry and release-failure cases. Both application CI jobs also passed. Local verification passed 36 checks and explicitly skipped the Docker-dependent check. See [deployment evidence](VERIFICATION_2026-09-25_DEPLOYMENT.md). It has not yet provisioned a server.

1. Store the supplied DigitalOcean management token as the repository Actions secret `DO_PROVISION_TOKEN`. Never put its value in Git, documentation or logs. The setup workflow receives GitHub's temporary repository token separately.
2. Run **Set up GymMembership** from `main`; changes to `infra/digitalocean/launch.json` also trigger setup. It waits for **Application checks** to pass for that exact current `main` commit before provisioning. Pull requests cannot run the setup job or receive its deployment credential.
3. Setup creates only the new project, key and server, then verifies the server's membership in GymMembership. Ownership checkpoints live on `deployment/gymmembership-<deployment-id-prefix>` in `infra/digitalocean/ownership.json`; a workflow artifact retains another copy. These records contain IDs and status, never secrets.
4. Cloud-init installs Docker and a `gymmembership-deploy.timer`. The server checks the public repository about every five minutes. It deploys only the exact current `main` SHA with a successful completed push run of `check.yml`, downloads that commit, and rechecks approval after building it. No GitHub access token or SSH deployment credential is needed for these public-repository updates.
5. Releases are serialized on the host. The controller validates network exposure, keeps the database on its existing volume, runs migrations with the administrator, applies the non-owner runtime grants, and starts the application. It checks localhost readiness, public HTTPS and the `X-GymMembership-Release` header before recording success.

If the setup secret is missing, the workflow reports that no resources were created. Adding the secret alone does not start setup; run the workflow afterward. If the repository becomes private, the server's credential-free update route needs an explicit replacement.

## Recovery and verification

Failed migrations leave the current application running. If a new application release fails health checks, the controller attempts to restore the previous application and HTTPS configuration. It does not reverse database migrations. Future schema changes must remain compatible with the previous running release.

The controller takes a private local SQL dump before updating an existing deployment. This is a local recovery aid, not off-host backup or demonstrated restore evidence. Provider backups, retention, external monitoring and measured recovery remain operational work.

Controllers from the `feat/infra-ops` change onward (see [docs/features/infra-ops.md](features/infra-ops.md)) also take scheduled, encrypted `pg_dump -Fc` backups under `backups/scheduled/`, optionally copy them to S3-compatible storage (`BACKUP_S3_*` in `runtime.env`), verify a backup by restoring it into a scratch database (`hostops.py restore-check` or the Super admin "Verify the latest backup" action), report host metrics, execute a small allowlist of signed Super admin host actions (restart, rollback/restore, re-apply settings, pause/resume deploys, backup, verify, and a DNS-verified, automatically reverted platform address change with its old-address redirect) and serve coach custom domains through Caddy on-demand TLS gated by the API. After an operator rollback, `release-state.json` records a separate `serving` release so the newest controller keeps running and honours the deploy pause. None of this has been exercised on the live server yet.

## Recover Superadmin access

Use this when no one can sign in as a Superadmin, for example after a lost password. Email delivery is not configured, so the password-reset email cannot help. Root access on the server is the authority here. The first-admin bootstrap and `operator:role reset-mfa` rely on the same trust. The commands work only on the server. Nothing is exposed as a web route.

1. Sign in to DigitalOcean. Open **Droplets**, choose the trainsyou droplet (`gymmembership-8fc22b34edcc`), then open **Access** and click **Launch Droplet Console**. The console opens as `root`.
2. Run one of these commands. From a release that contains this change onwards, the script is part of the current release:

   ```sh
   S=$(python3 -c 'import json;print(json.load(open("/opt/gymmembership/release-state.json"))["current"])')
   bash /opt/gymmembership/releases/$S/infra/digitalocean/admin-access.sh list
   bash /opt/gymmembership/releases/$S/infra/digitalocean/admin-access.sh create you@example.com
   bash /opt/gymmembership/releases/$S/infra/digitalocean/admin-access.sh reset-password you@example.com
   ```

   - `list` prints only the email addresses of Superadmin accounts.
   - `create` adds a new verified Superadmin, even when one already exists. It also creates that account's platform administration workspace, with the account as owner. It refuses an email that already has an account. Set `ADMIN_ACCESS_NAME="Full Name"` before the command to choose the display name.
   - `reset-password` gives an existing account a new password and signs it out everywhere.

   The script asks for the password twice and does not show it on screen. It checks that both entries match and that the password is 16–128 characters long. The password goes to the api container on stdin only, never in arguments, the environment or logs. Each action writes an `admin_operations_audit` row with the reason `host recovery`, plus an audit event in the account's workspace.
3. **If the current release does not have the script yet**, the script says so. In that case, paste the whole block below into the console. It creates a new Superadmin in the same way as `create`, using only code that is already in earlier releases. Keep the last line last: it asks for the email, and then the password twice.

```sh
JS=$(cat <<'EOF'
import { randomUUID } from "node:crypto";
import { createDatabase, event } from "@trainer/db";
import { passwordHash } from "./apps/api/src/auth.ts";
let p = "";
for await (const c of process.stdin) p += c;
const email = String(process.env.E).trim().toLowerCase();
if (/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(email) === false) throw new Error("Invalid email");
if (p.length < 16 || p.length > 128) throw new Error("Password must be 16-128 characters");
const hash = await passwordHash(p), db = await createDatabase();
try {
  await db.system(async (tx) => {
    await tx.query("SELECT pg_advisory_xact_lock(hashtext('platform-first-admin'))");
    if ((await tx.query("SELECT 1 FROM users WHERE email=$1", [email])).length) throw new Error("This email already belongs to an account");
    const u = randomUUID(), t = randomUUID(), o = { tenantId: t, userId: u, role: "owner" };
    await tx.query("INSERT INTO users(id,email,name,password_hash,email_verified,platform_role) VALUES($1,$2,'Platform administrator',$3,true,'admin')", [u, email, hash]);
    await tx.query("INSERT INTO tenants(id,slug,name) VALUES($1,$2,'Platform administration')", [t, "platform-" + t.slice(0, 8)]);
    await tx.query("INSERT INTO memberships(tenant_id,user_id,role) VALUES($1,$2,'owner')", [t, u]);
    await tx.tenant(o, (s) => event(s, o, "platform.admin_recovered", u, { reason: "host recovery" }));
    await tx.query("INSERT INTO admin_operations_audit(id,actor_id,action,subject_id,data) VALUES($1,$2,$3,$4,$5)", [randomUUID(), u, "platform.admin_created_by_host", u, JSON.stringify({ reason: "host recovery", by: "host_operator" })]);
  });
  console.log("Superadmin " + email + " created. Sign in, then enroll an authenticator in Account security.");
} finally {
  await db.close();
}
EOF
)
R=/opt/gymmembership; S=$(python3 -c 'import json;print(json.load(open("/opt/gymmembership/release-state.json"))["current"])'); read -rp 'New Superadmin email: ' E; read -rsp 'New password (16-128 characters): ' P; echo; read -rsp 'Repeat the password: ' Q; echo; if [ "$P" = "$Q" ]; then printf %s "$P" | (cd "$R/releases/$S" && env -i PATH="$PATH" RELEASE_TAG="$S" docker compose --project-name gymmembership --env-file "$R/runtime.env" -f compose.yaml -f "$R/edge.json" exec -T -e E="$E" api node --import tsx --input-type=module -e "$JS"); else echo 'The passwords do not match; nothing changed.'; fi; unset P Q
```

4. Sign in at the site with the email and the new password. Authenticator enrollment is still required for all platform actions. Open **Account security**, scan the code with an authenticator app, then enter the 6-digit code. Store the recovery codes safely. After that, open **Superadmin settings**. If a reset account's authenticator is also lost, run `OPERATOR_EMAIL=you@example.com npm run operator:role -- reset-mfa` in the api container, or use `create` with a new email.

## Host safeguards

- **Retention.** After a deployment is recorded, the controller keeps only the current and previous release trees and `trainer-brain:<sha>` images. It removes other release trees and leftover `.unpack-*` directories. Image removal is never forced, so an image still used by a container remains. Build cache older than seven days is pruned. The seven newest complete `backups/<time>.sql` dumps are kept, and dumps are pruned only at this point. A dump that fails part-way is deleted, so it cannot displace a complete one. A failed or retried deployment prunes nothing, dumps included, so the dump taken before its migration survives every retry. Retention problems are logged and retried after the next successful deployment.
- **Missing runtime secrets.** New secrets are generated only on a new host. If `runtime.env` is missing but `release-state.json`, `runtime.fingerprint`, a release, a backup or the `gymmembership_postgres_data` volume exists, every cycle stops with a restore error. It does not create credentials that cannot open the existing database or the encrypted records. To recover, restore the original `runtime.env` with mode 600 from its private copy. `runtime.fingerprint` holds only a SHA-256 of the encryption key, for comparing a restored file. Keep a private off-host copy of `runtime.env`; the host does not create one.
- **Compose allowlist.** Before building, the controller checks the rendered Compose configuration:
  - Services must be exactly database, migrate, api, web, worker and edge.
  - Services must not use privileged mode, added capabilities, devices, host or shared namespaces, `network_mode`, the engine socket, security options, secrets/configs or env files.
  - Mounts are limited to the `postgres_data`, `caddy_data` and `caddy_config` volumes and the read-only edge Caddyfile.
  - Only migrate may build, only from its own release directory, and without host access.
  - The database and edge images stay pinned.
  - Networks must be private bridge networks.

  Adding a service or volume, or upgrading a pinned image, takes two `main` commits: the first extends the allowlist in `host.py` and deploys, and the second changes Compose.
- **Residual risk.** Write access to `main` still controls the server. Once a commit passes `check.yml`, its Dockerfile is built and its `host.py` becomes the root controller on the next cycle. The allowlist stops obvious Compose escalation, not a deliberate controller change. Branch protection and review on `main` remain the real control. Root SSH is key-only.
- **CI topology smoke.** The `compose-topology` job in `check.yml` builds the image and starts database, migrate, api, web, worker and a loopback HTTP Caddy edge with throwaway secrets, following the controller's order. It checks the following through the edge:
  - readiness and a web-signed host context;
  - the home page;
  - an anonymous 401;
  - a cross-origin 403;
  - a worker cycle that succeeded;
  - that no service restarted.

  Deployment therefore waits for the topology smoke as well.

On the owned host, inspect `cloud-init status --long`, `journalctl -u gymmembership-deploy.service` and `systemctl status gymmembership-deploy.timer`. Do not print runtime environment files or rendered Compose configuration, which contain credentials. Retain the new project/server IDs, selected quote, exact release SHA, migration/runtime-role evidence, HTTPS response and a subsequent Git-triggered update before declaring automatic deployment operational.

## Live deployment — 27 September 2026

The owner supplied a DigitalOcean token in the working session on 27 September and asked for a new project with everything deployed under it. The token was used only from the coordinating session, from a private scratch file, and was never written to Git, documentation, cloud-init or logs. Existing projects and resources were only listed, never changed.

| Resource | Created ID |
| --- | --- |
| Project `GymMembership` (Development, Web Application) | `0edd5213-c97c-4d27-9429-ddc878854ddc` |
| SSH key `gymmembership-8fc22b34edcc` (the committed public key) | `59625985` |
| Droplet `gymmembership-8fc22b34edcc` (blr1, `s-2vcpu-4gb`, Ubuntu 24.04, quoted USD 24/month) | `604067976` |

- **Provisioning route.** This session has no raw GitHub token and cannot set the `DO_PROVISION_TOKEN` Actions secret, so the create-only provisioner in `infra/digitalocean/provision.py` was driven locally. Every cloud call, collision check, budget check and project assignment used the repository code unchanged. Only the ownership checkpoint was kept in a private local file instead of the deployment branch; the IDs above are the durable record.
- **Address.** `https://gymmembership.64.227.151.196.sslip.io`. Caddy obtained a certificate; plain HTTP redirects to HTTPS.
- **First deployment.** Cloud-init installed Docker and the five-minute timer. The controller deployed the checked `main` commit `2708f21`, served readiness with the matching `X-GymMembership-Release` header about five minutes after the Droplet became active, and created the first Superadmin from a one-time private request (see below).
- **No SSH from the automation environment.** Outbound SSH is blocked there. The one-time Superadmin request in `host.py` (`bootstrap_pending_admin`) exists for this reason. Its password was rotated immediately through the application, so the first-boot value in instance metadata is no longer valid. The committed public key is registered on the Droplet; the DigitalOcean web console also works without it.
- **Live checks.** The results are in `docs/VERIFICATION_2026-09-27_LIVE_DEPLOYMENT.md`. Registration was opened only for the test window, using clearly labelled placeholder legal documents, and is closed again (`LEGAL_PENDING`).
- **Updates.** Verified on 27 September: after PR #2 merged, the server deployed `main` `eb7b678` automatically about three minutes after its `check.yml` push run passed, with an interruption of under a minute. The controller from each deployed release now runs the host.

Infrastructure setup does not enable live commerce, payouts, nutrition, imports or real provider integrations. Existing legal/provider/feature flags stay disabled until their respective evidence exists. Real customer health-data placement and model qualification remain separate decisions.
