# Free Cloud Storage Research for 1.3 GB Encrypted Linux Backups (June 2026)

**Use case:** Store a 1.3 GB encrypted directory from a Linux VM in the cloud for free, with no credit card on file, from Pakistan on ad-only income. Linux CLI tool required; headless (no browser) flow preferred.

**TL;DR:**
- **Top pick: Backblaze B2** — 10 GB free, S3-compatible, rclone works perfectly, **no credit card required**, zero surprise bills, reliable.
- **Backup pick: HuggingFace Hub (private dataset)** — ~50 GB free private storage, no card, `hf upload` CLI, headless token auth. Off-label use but works.
- **Avoid: Cloudflare R2** (now requires credit card, even on free tier), **Mega.nz** (transfer quota + third-party client blocked), **Notion** (5 MB per file on free tier, useless).

---

## Comparison Table (June 2026)

| # | Provider | Free Storage | Free Egress | Card Required | Signup Friction | Linux CLI | rclone | Per-File Limit | Headless Auth | Reliability |
|---|----------|--------------|-------------|---------------|------------------|-----------|--------|----------------|---------------|-------------|
| 1 | **Cloudflare R2** | 10 GB | **Unlimited (truly $0 egress)** | **YES — card mandatory since 2025** | High (KYC + card) | s3cmd, aws-cli, **rclone** | ✅ native | 5 TiB | API token (easy) | Excellent |
| 2 | **Backblaze B2** | 10 GB | 1 GB/day free, then 3× stored volume free/month | **NO** | Low (email only) | s3cmd, aws-cli, **rclone** | ✅ native + S3-compat | 10 GB (B2) / 5 TB (S3) | Application Key (easy) | Excellent |
| 3 | **HuggingFace Hub** | ~50 GB private, "best-effort unlimited" public | Unlimited (downloads) | **NO** | Low (email) | **`hf` CLI** (official), git LFS, Python lib | ❌ (use hf CLI / Python) | 50 GB per LFS file (effectively none for this use) | **`HF_TOKEN` env var** | Good (not for general storage) |
| 4 | **Mega.nz** | 20 GB | **Dynamic, IP-based 6h window** | NO | Medium (email + captcha) | **MEGAcmd** (official); megatools **BLOCKED** since Jul 2025 | ❌ (not supported) | Effectively unlimited | Login + password (avoid third-party) | Good (but aggressive throttling) |
| 5 | **Google Drive** | 15 GB (shared with Gmail/Photos) | Generous daily quota via API | NO (but OAuth needed) | Low (Google account) | **rclone** ✅ | ✅ native | 5 TB per file | **OAuth on headless = pain** (needs SSH tunnel or `rclone authorize`) | Excellent |
| 6 | **Koofr** | 10 GB | 1 TB/day public share | **NO** | Low (email, EU) | WebDAV, **rclone** ✅ | ✅ native | Unlimited | App password (easy) | Good |
| 7 | **GitLab.com (LFS)** | 10 GiB / project | LFS bandwidth: 1 GB/month free | **NO** | Low (email) | git + git-lfs | ❌ (git push instead) | LFS 5 GB default | SSH or HTTPS token (easy) | Excellent (project read-only if exceeded) |
| 8 | **Telegram Bot API** | "Unlimited" (chat history) | n/a | **NO** | Medium (create bot via @BotFather) | curl, python-telegram-bot, megatools-style libs | ❌ | **50 MB standard / 2 GB with self-hosted Bot API server** | Bot token (easy) | Good (privacy concerns; not real cloud) |
| 9 | **Notion API** | Free workspace | n/a | NO | Low (email) | Notion SDK | ❌ | **5 MiB per file on FREE workspace** (NOT 20 MB) | Integration token (easy) | Excellent — but **5 MB kills this use case** |
| 10 | **Storj DCS** | 25 GB (new accounts, reduced from 150 GB) | 25 GB / month download | NO for free tier, card needed to exceed | Low (email) | **`uplink` CLI**, **rclone** via S3 gateway | ✅ via S3 compat | 64 GiB per upload (segmented) | API key + encryption passphrase | Good (decentralized) |
| — | Sia | No free tier (renter pays hosts in Siacoin) | n/a | NO | Low (wallet setup) | `renterd` | ✅ via S3 gateway | n/a | Wallet key | Experimental |

---

## Critical Landmines

1. **Cloudflare R2 now requires a credit card on file even for the free tier.** Confirmed by a Cloudflare team member in Feb 2025 community thread: "It's a paid product with a free tier. Big difference. And CC is required so users are charged when their usage exceeds the free limit." Older blog posts claiming "no card needed" are outdated. ❌ **Disqualified for this user.**

2. **Mega's third-party `megatools` is blocked as of July 2025.** Mega returns HTTP 402 to all megatools requests (account registration also blocked). You must use the official **MEGAcmd** (still recommended by Mega). MEGA support has been known to ban accounts that trigger the 402 challenge repeatedly. ⚠️ Use only MEGAcmd.

3. **Mega's transfer quota is dynamic, IP-based, rolling 6-hour window** for free users. There is **no fixed monthly limit**. A 1.3 GB restore on a flaky connection may trigger quota exhaustion that takes hours/days to clear. Transfers auto-resume after 48h. **Catastrophic for DR scenarios.** ⚠️ Mega is fine for *upload* (which uses storage quota, not transfer quota), but **recovery is unreliable** on free tier.

4. **HuggingFace public repos are not actually "unlimited"** — since Dec 2024 there are mitigations and they ask users to ensure "uploads offer genuine value to the community." Storing personal encrypted backups on a public ML hub is a ToS grey area and your account could be flagged. Use **private** repos to be safe, where the free tier is ~50 GB (varies; check current docs).

5. **Notion's free workspace file limit is 5 MiB per file, NOT 20 MiB.** The 20 MiB number is for paid workspaces. The 5 GB multi-part upload is paid-only. **1.3 GB backup is impossible to store in Notion free tier.** ❌

6. **Google Drive headless OAuth is painful.** You must either (a) SSH-tunnel the rclone browser auth, or (b) run `rclone authorize "drive"` on a machine that has a browser and paste the token back. Not impossible but high friction for a single user.

7. **GitLab.com becomes read-only if the 10 GB LFS limit is exceeded** (and CI/forks still count). For 1.3 GB it's fine, but no headroom for growth.

8. **Backblaze B2 free egress**: 1 GB/day free PLUS 3× your average stored volume. With 1.3 GB stored, you have ~3.9 GB/month free egress. Rclone's typical restore would be ~1.3 GB — fits in 1 GB/day if done in one go. Recovery multiple times in a day may exceed.

9. **Telegram is not a real backup medium.** Files are stored as messages in a chat (or channel), not as durable blob storage. If your bot gets banned or your account flagged, data is gone. Also: storing a 1.3 GB single file requires the **self-hosted local Bot API server** (the cloud one caps at 50 MB upload).

10. **Storj free tier was reduced from 150 GB → 25 GB for new accounts in late 2024.** Existing grandfathered accounts may still have 150 GB. Free tier uploads capped at 50 GB/month. Bandwidth: 25 GB/month download.

---

## Top 3 Recommendations (with reasoning)

### 🥇 #1: Backblaze B2 — *Best for a generic encrypted backup*

**Why:**
- 10 GB free is plenty for a 1.3 GB encrypted tarball (with room for 6–7 rotated versions).
- **No credit card** ever required for the free tier — you can use it forever without being billed.
- Minimum billing threshold is $0.50, and you'd need to add a card to ever hit that.
- S3-compatible + first-class rclone support = identical workflow to enterprise S3.
- Headless auth is trivial: create an **Application Key** in the B2 web UI (1 click), paste `keyID` and `applicationKey` into `rclone config`. No OAuth, no browser tunnel.
- 11 years 9×9 durability reputation, used by millions, S3-compatible.
- You can wrap rclone in client-side encryption (rclone crypt) so even Backblaze can't read the data — defense in depth on top of your own pre-encryption.

**Caveats:** Daily egress cap of 1 GB (the 3× multiplier gives you ~3.9 GB/month). Daily Class B/C transaction cap of 2,500 — fine for weekly backups.

### 🥈 #2: HuggingFace Hub private dataset — *Off-label but surprisingly well-suited*

**Why:**
- Free private storage ~50 GB (verify current quota on HF docs).
- **No card**, no KYC, just email.
- Per-LFS-file limit is 50 GB — your 1.3 GB file is a non-issue.
- `hf upload` CLI works headlessly with `HF_TOKEN` env var (or `hf auth login --token hf_xxx`). No browser needed.
- LFS deduplication means subsequent incremental uploads of similar content use little extra storage.
- Upload resume is built-in.
- Repository can be marked private so only you see the file.
- Auth token: go to huggingface.co → Settings → Access Tokens → New Token (write permission) → paste into env.

**Caveats:** HF is an ML platform, not generic blob storage. ToS technically allows it but the "abuse mitigation" framing means high-volume non-ML use could draw scrutiny. Realistic for low-frequency (weekly/monthly) backups of a single 1.3 GB tarball. Not ideal for hot mirrors.

### 🥉 #3: Koofr (10 GB) + Mega.nz (20 GB) — *Defense-in-depth pair*

Use both. Koofr for primary offsite (WebDAV/rclone, EU GDPR, generous 1 TB/day public transfer), Mega for the *second* offsite copy. This satisfies the 3-2-1 backup rule (3 copies, 2 media, 1 offsite) for free.

- **Koofr:** rclone crypt + rclone sync to Koofr. App-specific password for auth (no OAuth). 1 TB/day public transfer means even a full restore is uncapped.
- **Mega:** 20 GB is comfortable, but only use **MEGAcmd** (not megatools). Upload 1.3 GB is fine; **recovery via free tier is the weak link** due to dynamic transfer quotas. Treat as write-only cold archive.

---

## Concrete Next Steps — Top Recommendation (Backblaze B2)

**On a machine with a browser (your laptop or phone):**
1. Go to https://www.backblaze.com/b2/cloud-storage.html and click "Start for Free" → sign up with email (no card asked).
2. After email verification, in the B2 web console: **Buckets** → "Create a Bucket" → name it (e.g., `linux-vm-backup`), set to **Private**, default encryption enabled, lifecycle: keep only last 7 versions.
3. Left nav → **Application Keys** → "Add a New Application Key" → name it `rclone-vm`, restrict to that bucket, capabilities: **Read & Write**, no expiry. **Copy the `keyID` and `applicationKey`** — the key is shown only once.

**On the Linux VM (headless):**
```bash
# 1. Install rclone
curl https://rclone.org/install.sh | sudo bash

# 2. Create an encrypted remote layer (rclone crypt) wrapping B2
rclone config
#   n) New remote
#   name> b2crypt
#   Storage>  crypt
#   remote> b2:linux-vm-backup/encrypted
#   filename_encryption> standard
#   directory_encryption> true
#   password>   # generate with: rclone obscure - (paste a strong passphrase; SAVE IT OFFSITE)
#   salt>       # press Enter, then re-run obscure for a second passphrase
#   y) Yes this is OK

# Now create the B2 backend (the "b2" remote rclone expects inside the crypt layer):
#   n) New remote
#   name> b2
#   Storage>  b2
#   account>  <paste keyID>
#   key>      <paste applicationKey>
#   (leave endpoint blank)
#   y) Yes this is OK

# 3. Test
rclone lsd b2crypt:

# 4. First backup (dry run)
rclone sync /path/to/encrypted-backup b2crypt:backup-2026-06-17 --progress --dry-run

# 5. Real sync
rclone sync /path/to/encrypted-backup b2crypt:backup-2026-06-17 --progress \
  --transfers 4 --checkers 8 --bwlimit 8M

# 6. Cron weekly backup (every Sunday 03:00)
echo "0 3 * * 0 rclone sync /path/to/encrypted-backup b2crypt:backup-\$(date +\\%Y-\\%m-\\%d) --transfers 4 --bwlimit 8M --log-file=/var/log/rclone-b2.log" \
  | sudo crontab -
```

**On restore (from any machine):**
```bash
rclone copy b2crypt:backup-2026-06-17 /restore/path --progress
# Or to list snapshots:
rclone lsd b2crypt:
```

**Why rclone crypt (on top of your own encryption)?** Defense in depth. Your existing encryption (gpg, age, luks, etc.) is primary; rclone crypt adds an opaque layer so filenames, directory structure, and any metadata are also encrypted. Backblaze literally cannot see what's inside. The crypt passphrase is the second secret you need to protect.

---

## Concrete Next Steps — Backup Option (HuggingFace Hub)

```bash
# On the Linux VM
pip install -U "huggingface_hub[cli]"
export HF_TOKEN=***   # from huggingface.co/settings/tokens

# Create a private dataset repo
hf repos create my-backups --type dataset --private

# Upload the encrypted tarball
hf upload my-backups /path/to/backup.tar.gz backup-2026-06-17.tar.gz \
  --repo-type dataset

# List + download
hf download my-backups backup-2026-06-17.tar.gz --repo-type dataset --local-dir /restore
```

Add `export HF_TOKEN=***` to `/etc/environment` or systemd unit; no browser needed on the VM.

---

## Sources / Data Currency

All data verified via web search against current (May–June 2026) sources:
- Cloudflare R2 free tier & card requirement: Cloudflare Community thread Feb 2025; Nubbo 2026 R2 guide.
- Backblaze B2: Backblaze blog (10 GB free, no CC, application key flow), rclone B2 docs, rclone forum threads.
- HuggingFace: HF storage-limits docs, HF forum threads (Dec 2024 quota change), HF CLI reference.
- Mega: mega.io/pricing (20 GB free), HF Help center transfer-quota page, megatools xff.cz news (Jul 2025 block), rclone forum "got banned" thread.
- Google Drive: rclone drive docs, rclone forum headless auth threads.
- Koofr: koofr.eu/pricing, koofr.eu blog "Learning the basics of Koofr with rclone".
- GitLab: docs.gitlab.com/user/storage_usage_quotas (10 GiB LFS free).
- Telegram: BigMike.help 2026 article, tdlib/telegram-bot-api repo, stackoverflow threads.
- Notion: developers.notion.com/guides/data-apis/working-with-files-and-media (5 MiB free / 5 GB paid).
- Storj: forum.storj.io free-tier-update thread (25 GB for new accounts), Storj docs Quickstart Uplink CLI.
