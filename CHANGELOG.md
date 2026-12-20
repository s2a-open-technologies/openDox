# Changelog

All notable changes to openDox are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Versions are bumped via `python scripts/bump_version.py` (patches/minor/major)
and tagged in git (`--commit` flag), which also moves this file's
`[Unreleased]` section under the new version heading. Pushing the resulting
`vX.Y.Z` tag triggers `.github/workflows/release.yml`, which attaches that
section as the GitHub Release notes.

## [Unreleased]

### Fixed
- **Log no longer contains user text** — `GET /record/{id}` printed the whole decrypted record, and SQL statement
  logging (`echo=True`) wrote every query with its parameters to the container log. SQL logging is now off by default
  (`SQL_ECHO=true` to debug); `LOG_LEVEL` controls the rest.
- **System tab no longer hangs when object storage is unreachable** — boto3 timeouts (5 s connect, 2 attempts), a 8 s
  limit per service check, and the S3 error is now logged. Audio download answers 404 instead of 500 on a connection
  error.
- `garage-init`: `curl` calls have timeouts, so a hanging admin API no longer blocks silently.

## [0.12.1] — 2026-11-26

### Added
- **Update hint for admins** — a banner in the dashboard when a newer openDox release exists, with a link to the
  GitHub release; dismissing is remembered per version. `GET /settings/update-check/` (admin and demo viewer, cached
  lookup, fail-open). `OPENDOX_LATEST_RELEASE_URL=""` turns the lookup off. API reference in `docs/api.md`.

### Documentation
- Complete API reference (`docs/api.md`); `docs/pii.md` explains the shared API key for headless EntityGuard.

## [0.12.0] — 2026-11-25

### Added
- **User manual in the profile dialog** — new tab *Handbuch* for every user, with the download link of the user
  manual of the running version. `GET /settings/manuals/` is now open to all signed-in users; roles other than admin and
  demo viewer only get the user manual (no administration/installation manual, no release page).
- **LLM status in the System tab** — an *LLM* line next to Live and Transcription: reachable, API key accepted and
  the configured model listed by the server (a cheap `/models` call, not a chat request); off when the LLM is disabled.
- **Web UI in Spanish** (`es`) — selectable in the profile next to German and English, including the
  "Kein Medizinprodukt" disclaimer and first-login gate. Locale files only.
- **Translation: dictate in your native language** — off by default. Admins switch it on in the new tab
  *Übersetzung* and release it for all or selected users (user management), with the allowed dictation languages.
  Users then pick a *Diktiersprache* when recording or uploading. Whisper transcribes in that language, the configured
  LLM translates literally, sentence by sentence, into the **instance language** (Whisper setting, usually German),
  and the summary is built from the translation. The original stays the transcript. The transcript view shows the
  sentence pairs, highlights sentences whose numbers differ, lets users correct single sentences and asks for a
  separate confirmation. Without an LLM summary the translation is the result text, also for the desktop client.
  The live preview is skipped for languages the live model does not know (e.g. Arabic). Web UI only.

- **Manuals in the admin UI** — new admin tab *Handbücher* with download links to the user, administration and
  installation manual of the running version, straight from its GitHub release. `MANUALS_DOWNLOAD_BASE_URL`
  (`{version}` is replaced) points the links at an internal mirror instead.

- **DPIA template** — `docs/dsfa-vorlage.md`: a pre-filled template for the data protection impact assessment
  (Art. 35 GDPR) that operators complete and own; risks, measures and code references from the product side.

### Security
- **Translation uses the PII sanitizer** — with EntityGuard configured, names are masked before the transcript goes to
  the LLM for translation and re-inserted afterwards (fail-closed, like the summary).

### Fixed
- **Failed transcriptions show their real cause** — a Whisper error (wrong model name, server down) used to come
  back as an empty text, the LLM then ran on nothing and the record showed "LLM response was empty". The ASR backend
  now raises `ASRError` with the server's message, and an empty transcript skips the LLM step.
- **ASR connection test was always green** — it only checked that the server answered. It now also checks that the
  configured model exists (`/models`), names the available ones if not, and saves the form first, since it tests the
  stored settings.
- **"Unsaved changes" after a finished transcription** — the fresh transcript/summary was compared with a stale copy
  of the record and flagged as unsaved.
- **Transcription language setting is applied** — the final Whisper call now uses the language set under
  *Dienste → Whisper / ASR*; before it always sent `de`.

## [0.11.4] — 2026-11-19

### Fixed
- **LDAP groups in sub-OUs** — group names were only matched as `cn=<name>,<Base DN>`, so a group in any deeper or other
  organisational unit never matched and nobody could log in. Names are now looked up in the whole tree below the base
  DN, by `cn` and on Active Directory also by `sAMAccountName`; a name that exists more than once counts for none (enter the DN then). The group fields also accept full DNs,
  separated by semicolons, for groups outside the base DN. Existing comma-separated name lists keep working.

### Security
- **LDAP/SSO takeover of a local account** — an LDAP or SSO login with the name of an existing local account lands in
  that account (as before), but now removes its local password (audit `user.local_password_removed`). Before, the old
  password kept working and got past the group gate, the role sync and a lock in the directory. The user management no
  longer offers a password for LDAP/SSO accounts and locks their role (it comes from the groups and is changed in the
  directory), `PUT /auth/users/{id}` refuses a password (400 `password_managed_externally`) or a role change (400
  `role_managed_externally`); `UserRead` now carries `auth_source`.

## [0.11.3] — 2026-11-06

### Added
- **Client update hint** — `GET /settings/client-config/` now also returns `latest_client_version`, the newest
  openDox client release (asked from GitHub by the server, cached 6 h, failures 15 min). The desktop client only shows
  it as a note in its settings dialog; rollout stays with the customer's IT. `CLIENT_LATEST_RELEASE_URL=""` turns the
  lookup off (e.g. networks without internet access).
- **Default category for everyone** — admins and moderators can mark a global category as *Standard für alle*
  (star button in Admin → Kategorien). It is preselected when a recording starts, in the web UI and the desktop
  client.

### Changed
- **Built-in prompt is read-only** — the shipped category "Allgemein" is renamed to **"Standard"** and marked as
  built-in. Its name, description and prompt can no longer be changed via UI, API or backup restore, and it cannot be
  deleted (intended purpose, `docs/zweckbestimmung.md`). Whisper prompt, dictionaries and LLM settings stay editable.
- **Audit log easier to read** — four columns instead of six (outcome under the action, role and IP under the user),
  more spacing, and colored outcomes (success green, failure red, denied amber).
- **Encryption key no longer listed as a service** — the System tab shows the `ENCRYPTION_KEY` check in its own
  "Sicherheit" card ("passt zum Datenbestand" / "passt nicht"); `/services-health/` returns it as `encryption_key`.
- **Client settings text corrected** — clients load the server defaults only at startup, and a value in the
  machine's `settings.json` (and the user's own choice for live view and record button) takes precedence.

## [0.11.2] — 2026-11-02

### Changed
- **Release tags build the app image** — pushing a `vX.Y.Z` tag now also runs the Docker Publish workflow for the
  app image (backend + web UI) next to the GitHub Release. Whisper, Parakeet and garage-init stay manual.

### Security
- **No exception details in API responses** — the LLM and LDAP connection tests return fixed error codes (timeout,
  unreachable, authentication, TLS, …) shown translated in the UI; the exception itself only goes to the server log.
  `/api/ready` names the failing dependency without its error text.
- Retrying an archived failed transcription accepts only a short alphanumeric file extension from the stored key
  and checks that the local path stays inside `chunks/failed/`.
- The CI workflow runs with a read-only token (`permissions: contents: read`).

## [0.11.1] — 2026-11-02

### Added
- **"Benutzerkategorien erlauben"** — operator switch in Administration → Kategorien (admins only). Personal
  categories with their own LLM prompt need it, since such prompts bypass the operator's control over the
  intended purpose (Zweckbestimmung §6). New column `llmsettingsmodel.personal_categories_allowed`,
  endpoint `GET/PUT /api/v1/settings/category-policy/`.
- **Optional LLM step** — a master switch (Administration → Dienste → LLM, *LLM-Verarbeitung aktiv*) and a
  per-category switch (*Zusammenfassung per LLM*) turn the summary off. Such recordings are only transcribed:
  no LLM, no PII sanitizer, no `processing_llm` step. The API then serves the transcript as `summarize`, so
  the desktop client keeps working unchanged and always gets the current transcript; the web UI shows a hint
  instead. Records carry a new `summary_enabled` flag. New columns `llmsettingsmodel.llm_enabled` and
  `categories.llm_enabled` (default on, so existing installations behave as before).

### Changed
- **User categories are off by default, also on existing installations.** Existing personal categories stay
  stored but disappear from the selection and have no effect (recordings run as uncategorised) until an
  admin allows user categories.
- **Admins no longer see other users' personal categories** (list, read, edit and delete answer 404), just like
  personal dictionaries. The admin category list shows global categories only.
- Moving a recording into another user's personal category is refused (404).

## [0.11.0] — 2026-10-28

### Added
- **Automatic logout after inactivity** — the web UI logs out after a configurable time without input
  (Administration → Authentifizierung → *Sitzung*, default 30 min, 0 = never). Never during a recording
  or while its transcription runs; activity in any open tab counts.
- **Directory re-check on session renewal** — every token refresh re-checks LDAP users with the service
  account (account gone, AD account disabled, removed from every permitted group) and renews OIDC users at
  the identity provider. A revoked account loses access within one access-token lifetime (30 min); the
  role follows the current groups. If the directory cannot be reached the session is kept. New columns
  `user.auth_source` and `user.idp_refresh_token` (encrypted), table `sessionsettingsmodel`.
- **Audit log** (Administration → *Audit*, admins only) — records administrative actions and security
  events: user management, every settings change (names of the changed fields, never values or
  credentials), global categories/dictionaries, languages, LDAP certificate upload, backup export/restore,
  retries of failed transcriptions, refused logins, denied requests (every HTTP 403) and role changes by
  the LDAP/OIDC group sync. Users working with their own recordings and successful logins are not logged,
  content never is. Filter by period, user, area and outcome, CSV export. Entries are deleted after
  `AUDIT_RETENTION_DAYS` (default 365). New table `auditevent`.
- **Automatic deletion of recordings** (Administration → Archivierung → *Automatisches Löschen*) — permanently
  deletes recordings older than a maximum retention set by the admin (transcript, summary and stored audio,
  archived or not; off by default). Users can choose a shorter period for their own recordings in their
  profile (*Aufbewahrung*), never a longer one. Recordings still being transcribed are skipped; every run that
  deletes something is recorded in the audit log. New columns `audiosettingsmodel.auto_delete_enabled`/
  `auto_delete_days` and `user.auto_delete_days`.
- **Discard failed transcriptions** — the admin list *Fehlgeschlagene Transkriptionen* has a *Verwerfen* button
  next to *Erneut versuchen*: it permanently deletes the retained audio and removes the entry (logged in the
  audit log). The recording itself stays with its user.

### Changed

- `.env.example` only lists deployment settings now: the Whisper/Parakeet endpoints (set in the admin UI) are gone, `SECRET_KEY` is empty instead of a working placeholder, and `FAILED_AUDIO_RETENTION_DAYS`, `ENCRYPTION_KEY_PREVIOUS`, `APP_PORT`, `WHISPER_COMPUTE_TYPE` and the private-CA variables are documented.
- The startup log no longer lists the trusted reverse-proxy addresses, only how many there are.
- Whisper quality settings: "Auf vorherigen Text bedingen" is now called "Vorherigen Text als Kontext nutzen" (EN: "Use previous text as context") and explains what it does and why it is off by default.
- Repository links (README, CONTRIBUTING, installation manual, CHANGELOG compare links, `bump_version.py`) point to `github.com/s2a-open-technologies/openDox`. The default desktop-client download URL now uses `github.com/s2a-open-technologies/openDox-client` directly instead of relying on the GitHub redirect from the old repository.
- Ruff import sorting treats `backend` as first-party (`known-first-party` was still a template placeholder).
- LDAP/OIDC settings: "Allowed groups" is now labelled "User groups", and its hint says that admin/moderator groups need not be repeated there. The LDAP search filter hint now explains what the filter is for (attributes such as object class or OU) instead of suggesting it for groups.

### Removed

- The unused `backend/views/root_view` router (`/health`, a second `/api/endpoint`). It was never mounted; liveness stays at `/api/endpoint`, version at `/api/version`.

### Fixed
- Deleting a recording whose transcription had failed left the audio retained for the retry behind
  (in `chunks/failed/` or the object-storage archive); it is now deleted with the recording.
- **Web UI no longer breaks silently after 30 minutes** — it now stores the refresh token (password and SSO
  login), renews the access token on 401 and retries, and shows the login page with a notice once the
  session really ends, instead of staying "logged in" with every request failing.
- `/auth/refresh` refused nothing but malformed tokens: deactivated or deleted users could renew forever.

### Security
- **Settings backup no longer contains credentials** — API keys (Whisper, Parakeet, LLM, EntityGuard, per-category
  LLM), the LDAP service-account password and CA certificate and the OIDC client secret are left out of the
  export, and a restore keeps the values stored on the server (an old backup can no longer put back a rotated
  key). The backup now also covers the OIDC settings and the desktop-client policy; credentials have to be
  entered once by hand on a new server.
- **A lock set in openDox now survives an LDAP or SSO login** — a successful directory login used to set the
  account active again, silently undoing the admin's lock. A locked account is now refused after the password
  check (403 `account_locked`, the web login shows "account locked"), for local, LDAP and OIDC users alike.
- The refresh token is sent in the request body instead of the URL (`POST /auth/refresh`), so it no longer
  lands in proxy access logs. The query parameter is still accepted for older desktop clients.
- Security fixes

## [0.10.7] - 2026-10-21

### Security
- Updated certifi to version to >=2026.10.19
Certifi versions before 2026.10.18 include the emSign ECC Root CA - G3 root certificate in their bundled CA store. Eight eMudhra intermediate CA certificates that chain to this root have compromised private keys and the CA has revoked them.

An attacker with one of the compromised keys can issue valid-looking certificates for any hostname. If the attacker is also on-path, they can intercept or modify TLS traffic from clients that trust the certifi bundle. Examples include requests, urllib3 and pip, and the Python.org macOS installer.

Certifi 2026.10.18 removed all emSign roots from the bundle. Certifi 2026.10.19 restored the emSign roots that are not affected. Upgrade to 2026.10.19 or later, and rebuild container images that vendor certifi.
- Updated vite to >=8.3.3
`launch-editor` checked fs.existsSync(fileName) before passing a supplied path to an editor command. On Windows, an attacker can bypass this check with a crafted path ending in \\..:line:column. This removes the requirement that the attacker be able to place a file with a malicious filename.
`launch-editor` forwarded file paths directly to editors without sanitization. If a path resembles a CLI flag, editors like Vim may interpret it as a command, potentially causing unintended file overwrites or command execution.
`launch-editor` did not escape % on Windows when passing an argument to cmd. When an environment variable contained a malicious value, it was possible that that content to be executed.

## [0.10.6] — 2026-10-21

### Changed

- Personal dictionaries now always apply to all of their owner's recordings, whatever the category; they no longer have to be attached to a personal category. Global dictionaries still apply only through the categories they are attached to, and the category form now offers only global ones.
- Profile → "My categories" is available to every role. Admins and moderators can create personal categories there (`POST /categories/` accepts `scope: "personal"`); global categories stay in the admin view.

## [0.10.5] — 2026-10-21

### Added

- `docs/asr-vergleich.md`: measured comparison of Whisper large-v3 and large-v3-turbo (int8, int8_float16, float16), Parakeet TDT 0.6B v3 (FP32/int8, GPU/CPU) and the term correction on synthetic dictations, with a recommendation and the limits of the measurement.

## [0.10.4] — 2026-10-20

### Security

- Recordings are now private to their owner, also towards admins. Previously the `admin` role could read, download, change and delete any user's recordings through the API (`GET /record/{id}`, `/record/{id}/audio`, `/list-records/{user_id}`, …) and attach to another user's recording WebSocket; the web UI never offered this. Retrying failed transcriptions stays admin-only and shows no transcript content.

### Added

- User manual (`docs/handbuch/benutzer/`) with a build script (`scripts/build_handbuch.sh`, Pandoc → DOCX/PDF/XWiki). The PDF is attached to every GitHub Release.
- Dictionaries for the medical term correction: named term lists, typed in or uploaded as `.txt`/`.csv` (one term per line, commas inside a term kept — e.g. the ICD catalog), and attached to categories. Admins/moderators manage global ones (Administration → Wörterbücher), every user their own (Profil → Meine Wörterbücher, private, also towards admins). Term correction is now fast with catalog-sized lists (`rapidfuzz.process.extractOne` instead of a per-term loop).
- Parakeet CPU image (`PARAKEET_DEVICE=cpu`, `cpu-*` tags) uses the int8-quantized model (~0.7 GB instead of ~2.5 GB, faster on CPU). Controlled by `PARAKEET_QUANTIZATION`; the GPU image stays on FP32.

### Changed

- The free-text fields "Korrektur-Glossar" (per category) and "Mein Wörterbuch" (per user) are replaced by dictionaries; the migration converts them. A dictionary only takes effect in the categories it is attached to: a personal dictionary no longer applies to every recording automatically, only in the user's own categories (it is attached to all existing ones during the migration).

### Removed

- The seed categories Kardiologie, Orthopädie and Gynäkologie, also from existing installations; recordings using them move to "Allgemein".
- `GET`/`PUT /api/v1/settings/my-dictionary/` (replaced by `/api/v1/settings/dictionaries/`).

### Fixed

- "Neue Aufnahme" from the transcript view and the upload dialog now preselect "Allgemein" instead of no category.
- Term correction no longer rewrites correct words. It compared only the Kölner Phonetik codes, which drop vowels, so error-free text was "corrected" with unrelated terms (measured: "Notaufnahme" → "Metformin", "Indikation" → "Appendektomie"; 16 wrong replacements in a clean dictation with just 27 terms). A replacement now also needs a similar spelling, a similar length and a matching word count, and correctly spelled terms stay untouched including inflected forms. On the benchmark dictations the correction now lowers the word error rate by 2–3 points for every ASR model with zero wrong replacements, instead of leaving it unchanged.
- A failed processing (e.g. the LLM step timing out) kept showing "Fehler" in the transcript view forever, even after the summary was regenerated successfully. Regenerating now resolves the failed task; the view shows what failed and what helps. The audio kept for the admin retry becomes the download audio when audio download is enabled, otherwise it is deleted.
- Parakeet loaded its ASR model twice (once for the live WebSocket, once for `/v1/audio/transcriptions`), roughly doubling its (V)RAM use. Both now share one instance. `PARAKEET_MODEL` now also applies to live transcription, which previously ignored it.

## [0.10.3] — 2026-10-17

### Fixed

- Whisper server: every transcription failed with `unexpected keyword argument 'metadata_errors'` on a fresh image build. `faster-whisper` 1.2.x passes that argument to `av.open()`, which PyAV 19 no longer accepts. The server now decodes audio itself via ffmpeg (`_decode_audio()`), so it no longer depends on the installed `av` version.

## [0.10.2] — 2026-10-16

### Changed

- Dialogs no longer fly in sideways when opening; buttons and other clickable elements show the pointer cursor; the recording orb is smoother and uses the openDox cyan; the client install path in the distribution hint is `%ProgramFiles%\openDox`.
- LDAP: new option "Resolve nested groups" (Active Directory, off by default) so members of sub-groups of the configured groups may log in too.
- LDAP and OIDC logins are now fail closed: only members of an allowed, admin or moderator group may log in; with no group configured nobody can. OIDC gained an `allowed_groups` setting (migration included). Local users are unaffected. **Upgrade note:** set the allowed groups before updating, otherwise LDAP/OIDC users are locked out.
- The Parakeet GPU image is built on `nvidia/cuda:13.0.2-cudnn-runtime-ubuntu24.04` (Python 3.12, **NVIDIA driver >= 580 on the host**) instead of CUDA 12.4.1 / Ubuntu 22.04: `onnxruntime-gpu >= 1.29` (needed for the arm64 build) requires Python >= 3.11 and is linked against CUDA 13, so the image could neither be built nor use the GPU with the old base. The Whisper GPU image is unchanged.
- The Docker images published by `docker-publish.yml` carry OCI labels and annotations (source repository, license, vendor, version, description), so the GHCR packages link to this repository. One failing image no longer cancels the others (`fail-fast: false`).

## [0.10.1] — 2026-10-15

### Changed
- Copyright holder of all source files, `REUSE.toml` and the README is now **S2A Open Technologies gGmbH** (rights transferred); Christopher Abanilla remains the author (`AUTHORS`). The license (AGPL-3.0-or-later) is unchanged.
- Contact address for security reports, the code of conduct and the author entry is now `christopher.abanilla@s2a-ot.digital`.

## [0.10.0] — 2026-10-15

### Added
- Several app instances can run side by side (see `docs/scaling.md`: nothing extra on one node, an nginx `hash` on `session_id` across nodes):
  - Settings changes reach every instance within `SETTINGS_CACHE_TTL_S` (default 30 s).
  - The login rate limit counts in Redis instead of per process.
  - Periodic jobs run on one instance per tick (Redis leader lock).
  - Concurrent starts no longer collide on migrations or the key rotation (PostgreSQL advisory locks).
  - The startup cleanup no longer deletes recordings that other instances are still writing.
  - Audio of a failed transcription goes straight to S3 (if configured), so any instance can retry it.
  - `TRUSTED_PROXY_IPS` now also accepts CIDR ranges.
- Resuming a recording on an app instance that does not hold its earlier audio is now refused with a clear error (`recording_audio_unavailable`, WebSocket close 1011) instead of silently continuing in a new, empty file.
- Final Whisper transcription now removes silence client-side before the server call (Silero VAD via `onnxruntime`, `vad_segmenter.py`): only speech is sent, in chunks of at most 28 s, in parallel and with a connection-error retry. It is always on and works the same against every Whisper server — vLLM hallucinated text on silence, looped on a `prompt` (WER 9 % -> 36 %) and rejected uploads over 25 MB. The pause length is `vad_min_silence_ms`; the "Qualität" settings tab is now always visible. If any chunk fails, no partial transcript is returned.

### Fixed
- A recording session rebuilt after the session store lost it (server restart without Redis, Redis data lost) no longer empties the PCM file of that recording: the audio already on disk is kept and appended to (`pcm_file.open_session_audio()`; a half-written sample at the end is cut off).

### Security
- `python-jose` (unmaintained, unpatched algorithm-confusion advisory) replaced by `PyJWT[crypto]` for local JWTs and OIDC id_token verification; invalid id_token signatures now return 502 instead of an unhandled error. `ecdsa` and `rsa` drop out as transitive dependencies.
- Locked transitive packages updated for open advisories (urllib3, anyio, pyasn1, starlette, langsmith, mako); frontend `http-cache-semantics` fixed.
- `decode_token()` no longer prints the token payload to stdout.

### Changed
- Frontend: `react-router-dom` 6 replaced by `react-router` 7 (fixes the open react-router advisory).
- Frontend: Tailwind CSS 3 -> 4 (CSS-first config in `src/index.css`, `tailwind.config.ts` removed, `tailwindcss-animate` -> `tw-animate-css`, `tailwind-merge` 3); removed the unused `lovable-tagger` dev plugin. `npm audit` is clean.

### Removed
- Near-live Whisper (`live_backend = "api"`: fixed chunks, overlap, LLM smoothing) — live text is Parakeet-only. Removes `chunk_correction_service.py`, `text_dedup.py`, the `chunk_length_s`/`overlap_s`/`left_context_s`/`live_beam_size`/`live_api_model` settings (migration `955c92f50534`; rows with `live_backend = 'api'` become `'disabled'`) and the matching admin fields. Old settings backups still restore; the removed fields are ignored.
- Unused, stale `requirements.txt` (pip freeze); `pyproject.toml` + `uv.lock` are the only dependency sources.

## [0.9.0] — 2026-10-08

### Changed

- **`ENCRYPTION_KEY` ist Pflicht.** Ohne einen gültigen Fernet-Key startet die
  App nicht mehr (`EncryptionKeyError`, kritischer Log-Eintrag), statt wie
  bisher mit einer Warnung im Klartext zu speichern. **Beim Update muss der Key
  gesetzt sein** (`.env` bzw. Docker-Secret `opendox_encryption_key`); bei
  `docker-compose.yml` bricht `docker compose up` ohne die Variable ab.
  Bereits im Klartext gespeicherte Altzeilen bleiben lesbar, werden aber nicht
  automatisch nachverschlüsselt. Der Health-Check „Verschlüsselung“ kennt den
  Status `disabled` nicht mehr.

- **Zeitstempel sind jetzt timezone-aware (UTC).** Das Backend schreibt
  `datetime.now(timezone.utc)` statt des naiven `utcnow()`; Voraussetzung für
  `sqlmodel` ≥ 0.0.47, dessen Datetime-Spalten naive Werte ablehnen. Migration
  `e3b7c1a95d42` wandelt `task.created_at`/`updated_at` und
  `user.disclaimer_accepted_at` unter PostgreSQL in `timestamptz` um (bestehende
  Werte gelten als UTC); SQLite bleibt unverändert. `sqlmodel` auf 0.0.48.
- **`pyproject.toml` pinnt nur noch direkte Abhängigkeiten.** Transitive Pakete
  stehen nur noch in `uv.lock`; die bisherigen exakten Pins führten bei
  Dependabot-Gruppen-PRs zu unauflösbaren Kombinationen.

- **Log-Zeilen im uvicorn-Format** (`INFO:     …`, farbig im Terminal) und
  Logger tragen den Namen ihres Moduls statt immer des Logger-Hilfsmoduls.
- **Abhängigkeiten aktualisiert** (FastAPI 0.142, langchain 1.4, openai 3,
  cryptography 50, ruff 0.16, Frontend-Minor-Updates). Dependabot hält npm- und
  Node-Majors sowie `onnxruntime-gpu` ≥ 1.30 (keine arm64-Wheels) zurück.
- **Parakeet-Live braucht eine GPU.** Die Doku sagt jetzt klar, dass das
  Streaming auf der CPU nicht echtzeitfähig ist; ohne GPU `live_backend` auf
  „disabled“ stellen oder Clients mit `?live=0` verbinden.

### Removed

- **`POST /api/v1/auth/register`.** Der Endpunkt war ohne Login erreichbar und
  legte ein aktives Konto mit Rolle `user` an. Konten legt jetzt ausschließlich
  ein Admin an (`POST /api/v1/auth/users`) oder sie entstehen beim ersten
  LDAP-/OIDC-Login. Das Frontend hat den Endpunkt nicht benutzt.

### Fixed

- **Key-Rotation deckt alle verschlüsselten Spalten ab.** Bisher wurden nur
  `record.content`/`summarize`/`pii_mapping` umverschlüsselt; `record.title`,
  `user.personal_glossary`, das LDAP-Bind-Passwort und das OIDC-Client-Secret
  blieben unter dem alten Key und waren nach einer Rotation nicht mehr lesbar.
  Ein Test prüft, dass neue `EncryptedString`-Spalten nicht vergessen werden.
  Wer bereits rotiert hat, muss diese vier Felder neu eingeben bzw. ihre Werte
  neu setzen.

## [0.8.3] — 2026-10-08

### Added

- **Admin → Clients: Desktop-Client verteilen und zentral einstellen** —
  Download-Links auf die Installer des openDox-Clients (neuestes GitHub-Release,
  `releases/latest/download/…`; der Server speichert keine Installer), eine
  fertige `settings.json` mit der Adresse dieses Servers und ausgefüllte
  Intune-/SCCM-Befehle (`GET /api/v1/settings/client-distribution/`, Admin und
  Demo-Viewer).
- **Client-Richtlinie** — Live-Ansicht, Diktiermikro-Modus, Zwischenablage
  (aus Verlauf heraushalten, Leeren nach N Sekunden) und Allow-Liste der
  Zielprogramme gelten global für alle Clients dieses Servers und haben Vorrang
  vor deren lokaler `settings.json`. Neue Tabelle `clientsettingsmodel`
  (Migration `c5e9a2d4f7b1`); `GET /api/v1/settings/client-config/` ist bewusst
  ohne Login abrufbar (der Client braucht sie vor der Anmeldung, der Inhalt ist
  nicht geheim), `PUT` nur für Admins.
- **Env-Variablen `CLIENT_SERVER_URL`** (Server-Adresse in der Client-
  `settings.json`, Standard: aus der Anfrage des Admins abgeleitet, inkl.
  `ROOT_PATH`) und **`CLIENT_DOWNLOAD_BASE_URL`** (Quelle der Installer-Links).
- **WebSocket `/ws/record?live=0`** — Clients ohne Live-Ansicht (openDox-Client)
  können die Live-Transkription pro Aufnahme abschalten: das Audio wird nur
  aufgezeichnet, kein Parakeet-Stream und keine Live-Inferenz; die
  Transkription nach dem Stop läuft unverändert. Ohne Parameter bleibt alles
  wie bisher.
- **Mehrsprachige Oberfläche (Deutsch/English)** — komplette UI über
  `i18next`/`react-i18next`; Übersetzungen als JSON unter
  `frontend/src/i18n/locales/<lang>/`, weitere Sprachen brauchen nur einen
  neuen Ordner (siehe AGENTS.md → "i18n"). Ein Test stellt sicher, dass alle
  Sprachen dieselben Schlüssel und Platzhalter haben.
- **Profil-Dialog** (`ProfileModal.tsx`) statt Einzel-Einträgen im Nutzermenü:
  Sprache, Mein Wörterbuch, Meine Kategorien und Design (Hell/Dunkel).
- **UI-Sprache pro Nutzer** — `User.ui_language` (Migration
  `d7a1c3e95b26`), `GET`/`PUT /api/v1/settings/my-language/`, zusätzlich in
  `/auth/me`.
- **Übersetzbare API-Fehler** — häufige Fehlermeldungen des Backends liefern
  jetzt `detail: {code, message, params}` (`api_error()`); das Frontend
  übersetzt sie über `errors.json`.

### Changed

- Nutzermenü: "Profil" und (für Admin/Moderator/Demo-Viewer) "Administration"
  ersetzen die Einträge "Design wechseln", "Meine Kategorien" und "Mein
  Wörterbuch". `MyCategoriesModal`/`MyDictionaryModal` entfallen.
- Zeitstempel in der Aufnahmeliste werden je nach Sprache formatiert
  (ohne Sekunden).
- Hinweistext zum Schwellenwert der Fachbegriff-Korrektur nennt jetzt das
  Feld "Korrektur-Glossar" statt "Whisper-Prompt".
- Fehlerantworten mit `detail` sind bei den umgestellten Fällen ein Objekt
  statt eines Strings (API-Clients, die `detail` als Text lesen, nutzen
  `detail.message`).

### Security

- **Einstellungs-Endpunkte gaben Geheimnisse ohne Anmeldung heraus.** `GET /api/v1/settings/`
  `llm-settings/`, `ldap-settings/`, `oidc-settings/` und `whisper-settings/` waren ohne Login
  erreichbar und lieferten LLM-/Sanitizer-/ASR-API-Keys, das LDAP-Bind-Passwort und das
  OIDC-Client-Secret. Jetzt: `llm-`, `ldap-` und `oidc-settings` nur für Admin (Demo-Viewer
  sehen sie ohne die Geheimnisse), `whisper-settings` bleibt öffentlich (die Recorder brauchen
  `live_backend` vor dem Login), enthält die API-Keys aber nur noch für Admins. **Wer eine Instanz
  aus dem Netz erreichbar betrieben hat, sollte diese Zugangsdaten rotieren.**

## [0.8.2] — 2026-09-29

### Added

- **Auto-Archivierung von Transkriptionen** — admin-konfigurierbar als
  **eigene Card** unter Admin-UI → Audio (zwischen Audio-Download und
  "Fehlgeschlagene Transkriptionen", `AutoArchiveConfig.tsx`): Schalter
  plus **frei wählbare Frist in Tagen** (Input-Feld, ganze Zahl 1–3650
  mit Inline-Fehlerhinweis und gesperrtem Speichern-Button bei
  ungültigem Wert; Server-Validierung auf `PUT /settings/audio-settings/`
  mit 422 als Rückfallebene). Standard 90, ab Werk aus.
  - **Funktionsweise**: Zeitgesteuertes Pendant zum "Archivieren"-Eintrag im
    Hamburger-Menü — der Hintergrunddienst setzt `Record.archived = True`
    für jede Aufnahme, deren Uhrzeit-Timestamp älter als die Frist ist. Die
    Aufnahme verschwindet aus **Aktuell** und taucht im **Archiv**-Tab
    (Datumsgruppierung) wieder auf; Inhalte bleiben unangetastet.
  - **Scheduler**: Neuer Lifespan-Loop in `run.py` (alle 6 h), der
    `auto_archive_service.auto_archive_old_records()` aufruft. Settings
    werden pro Tick neu gelesen — Umschalten/Frist-Änderung greift ohne
    Neustart.
  - **Robustheit**: pro Datensatz eigene DB-Session (ein Fehler blockiert
    den Restlauf nicht, nur Warn-Log), unparsbare Timestamps werden
    übersprungen, bereits archivierte Datensätze bleiben unangetastet —
    manuelles Wiederherstellen bleibt dauerhaft wirksam.
  - **Schema/Daten**: neue DB-Migration `b4d2f8a71c90` (Spalten mit
    Server-Defaults) auf `AudioSettingsModel`; die neuen Felder laufen
    automatisch über das bestehende Settings-Backup/Restore
    (Audio-Sektion) mit.
  - **Tests**: 10 neue Backend-Tests
    (`tests/services/test_auto_archive_service.py` — Parsing, Schwellwerte,
    Fehlerisolierung), 6 neue Frontend-Tests für die eigene
    `AutoArchiveConfig`-Card (Laden, freie Tages-Eingabe + Range-Gate,
    Persist-on-Save, Speicherfehler, readOnly) + aktualisierte
    `AdminModal`-Stub-Erwartung.

### Fixed

- **Admin-UI: "Audio"-Reiter umbenannt** in **"Archivierung"** (Navi-Label +
  Inhalts-Überschrift, Archiv-Icon statt Download-Icon) — der Reiter enthält
  Audio-Download, Auto-Archivierung und fehlgeschlagene Transkriptionen;
  "Audio" war mittlerweile irreführend. Reiter-Struktur/intern
  (`case 'audio'`) unverändert, nur Label/Icon/Überschrift.
- **Archiv-Übersicht: Layout** — Die Tagesliste stand ohne Karte direkt auf
  dem grauen Dashboard-Hintergrund (`bg-muted/30`). Beide Zustände
  (Tagesliste + "Wählen Sie links ein Datum"-Prompt) liegen jetzt auf
  weißem `bg-background` wie TranscriptView, die Tagesliste in einer
  vollbreiten `Card` (Header mit Zurück-Button/Datumslabel/Anzahl auf
  `bg-muted/50`, Zeilen darunter) — gleicher Card-Stil wie
  Recorder/Transkript-Ansicht.
- **Archiv-CI: 4 zeitabhängige Tests repariert** (3 × `Sidebar.test.tsx`,
  1 × `ArchiveDayList.test.tsx`) — rot seit dem Tag nach dem Feature-Commit:
  der `Date.now()`-Spy, den die Tests nutzten, wirkt nicht auf
  `new Date()` in `formatDateLabel()` (`lib/archive.ts`) — die „Heute"/
  „Gestern"-Erwartungen hielten nur am Commit-Tag 2026-09-23. Jetzt frieren
  die Tests die Uhr mit `vi.setSystemTime()` ein (echte Timer — Fake-Timer
  hängen Radix/userEvent-Interaktionen in jsdom auf) plus globaler
  `vi.unstubAllGlobals()`-Reset in `src/test/setup.ts`, damit die
  eingefrorene Uhr nicht in andere Test-Files leakt.

## [0.8.0] — 2026-09-28

### Added

- Personal dictionary: every user gets a private, per-user correction
  glossary ("Mein Wörterbuch", `UserDropdown.tsx` →
  `MyDictionaryModal.tsx`/`PersonalDictionary.tsx`,
  `GET`/`PUT /api/v1/settings/my-dictionary/`) that applies at final
  transcription regardless of which category was selected for the
  recording — merged with that category's glossary
  (`_build_correction_glossary()` in
  `background_transcription_service.py`). Deliberately never exposed to
  admins through any endpoint or schema, unlike personal categories.
- `Categories.glossary`: the term-correction glossary source is now a
  dedicated field, split off from `whisper_prompt`. `whisper_prompt` is
  only ever sent to Whisper as `initial_prompt`, which faster-whisper
  truncates to the last 224 tokens with no length check or warning —
  combining it with an arbitrarily long glossary risked silently dropping
  whichever part landed at the front. `glossary` has no such limit. A
  migration backfills `glossary = whisper_prompt` for existing categories
  so current term-correction behavior is preserved. New
  "Korrektur-Glossar" textarea in `CategorySettings.tsx`, independent of
  the existing "Transkriptions-Hint (Whisper)" field.
- Redis session-store auto-reconnect: when the app process starts while Redis
  is still down (single-container restart race — `depends_on` only orders
  initial compose creation), the in-memory fallback is no longer permanent.
  The services-health check (`/api/v1/settings/services-health/`) and the
  `/api/ready` readiness probe now trigger a live reconnect whenever
  `REDIS_URL` is configured but the active store is in-memory, swapping in a
  fresh `RedisSessionStore` at runtime via a mutable proxy
  (`backend/components/services/session_store.py`, 7 new tests in
  `tests/services/test_session_store_reconnect.py`).
- Voluntary SBOM generation in the Docker publish workflow: CycloneDX JSON
  SBOMs per published image variant (pinned to the exact manifest digest,
  `anchore/sbom-action`), plus `provenance`/`sbom` attestations on the
  build step. Deliberately voluntary — CRA obligations don't apply to
  non-commercial AGPL v3 OSS; the artifacts serve audit/procurement
  evidence instead.
- Rate-Limiting for the `/login` endpoint (sliding window, 5 requests/60s per
  client IP, HTTP 429 on exceed) with 10 pytest tests
  (`backend/components/services/rate_limiter.py`,
  `tests/auth/test_rate_limiter.py`).
- Frontend test coverage expanded to 31 test files (209 tests passing),
  including `ResizeObserver` global mock and fixed icon selectors
  (`lucide-ellipsis`).
- Governance files: `CHANGELOG.md`, `CODE_OF_CONDUCT.md`, CI/CD pipeline
  (GitHub Actions), Dependabot configuration, and issue/PR templates.

### Fixed

- Parakeet GPU image: `onnxruntime-gpu>=1.29.0` in
  `parakeet_server/requirements.gpu.txt` — aarch64 wheels only exist from
  1.29.0, so the arm64 half of the multi-arch build failed with "No matching
  distribution found" while the amd64 half built fine.
- AdminModal tab-switch remount bug: React reused component state between
  structurally identical tabs, leaving sub-tabs inactive (`key` props added).
- TranscriptView: `aria-label` on the icon-only summary copy button
  (accessibility).

## [0.1.0] — 2026-09-22 (retroactive tag on current `master`)

First documented snapshot. openDox is a medical transcription platform:
record audio → transcribe (Whisper/Parakeet two-stage ASR) → optionally
sanitize PII (EntityGuard) → summarize via LLM, organized by medical
category. AGPL-3.0-or-later; not a certified medical device.

### Added (highlights since project start)

- **Two-stage ASR**: Parakeet (onnx-asr, VAD-segmented WebSocket streaming,
  Silero VAD) for live transcription; Whisper (faster-whisper) for final
  high-quality re-transcription. Standalone servers for both
  (`parakeet_server/`, `whisper_server/`), CPU/GPU Docker variants with
  process-wide concurrency caps
  (`PARAKEET_MAX_CONCURRENT_DECODES`, `WHISPER_MAX_CONCURRENT_TRANSCRIPTIONS`).
- **Authentication**: local DB (bcrypt), LDAP (group-based role mapping,
  AD-compatible, filter-injection-safe, RFC-4513 guard), OIDC/SSO
  (Authorization Code Flow with discovery, group→role mapping,
  auto-provisioning). Per-login role re-sync.
- **RBAC**: roles `admin`, `moderator`, `demo_viewer`, `user`, enforced via
  FastAPI dependencies.
- **Field encryption**: Fernet-based `EncryptedString` column type for
  patient data (`record.content`, `summarize`, `pii_mapping`, `title`),
  settings secrets, plus binary-safe encryption for audio in S3-compatible
  storage.
- **Automatic encryption-key rotation**: `EncryptionKeyState` fingerprint
  table, batched re-encryption at startup, resumable; surfaced in
  services-health; `docker-swarm.rotation.yml` overlay for live rotation.
- **PII sanitizer integration (EntityGuard)**: token-based pseudonymization
  with mapping fallback via `difflib` word-level diff, fail-closed behavior,
  token re-injection into final summaries.
- **Audio download (S3-compatible)**: ffmpeg encode (mp3/ogg/flac/wav),
  client-side encryption, stored via boto3 (Garage bundled as default);
  served via streaming download endpoint. Failed-transcription audio
  retention (`chunks/failed/`) with admin retry and automatic S3 archival
  after `FAILED_AUDIO_RETENTION_DAYS`.
- **LLM summarization**: per-category system prompts and Whisper
  `initial_prompt` vocabulary hints, per-category LLM backend override,
  anti-placeholder-hallucination instruction enforced in code, LLM sampling
  parameters (temperature, max tokens, thinking control).
- **Session store**: Redis (production) with in-memory fallback; stale
  session cleanup, startup crash recovery for PCM/WAV scratch files.
- **Settings**: admin UI (Whisper/ASR, LLM, LDAP, OIDC, categories,
  languages, terminology), JSON backup/restore, services-health endpoint,
  caching with invalidation.
- **Deployment**: Docker Compose (dev/demo, port 20000), Docker Swarm
  production stack with secrets, Garage object storage with idempotent
  init container, ROOT_PATH sub-path deployment support, version bump
  tooling (`scripts/bump_version.py`), license-check tooling
  (`scripts/check_licenses.py`, `THIRD_PARTY_NOTICES.md` generation).
- **Documentation**: `SECURITY.md` (incl. Art. 32 measures table,
  vulnerability disclosure policy), `docs/data-mapping.md` (DSGVO/Art. 30
  starting point with flowchart), `docs/pii.md`, `docs/CONTRIBUTING.md`,
  audit checklist (`docs/audit-checklist-opendox.md`).
- **Testing**: 19 backend test files (pytest: security, auth/RBAC, OIDC,
  LDAP, services, records API), 31 frontend test files (vitest colocated).
- **Licensing**: full AGPL-3.0-or-later text in `LICENSE`, SPDX headers in
  all source files, REUSE spec compliance (`REUSE.toml`, `reuse lint` green).

[Unreleased]: https://github.com/s2a-open-technologies/openDox/compare/v0.12.1...HEAD
[0.12.1]: https://github.com/s2a-open-technologies/openDox/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/s2a-open-technologies/openDox/compare/v0.11.4...v0.12.0
[0.11.4]: https://github.com/s2a-open-technologies/openDox/compare/v0.11.3...v0.11.4
[0.11.3]: https://github.com/s2a-open-technologies/openDox/compare/v0.11.2...v0.11.3
[0.11.2]: https://github.com/s2a-open-technologies/openDox/compare/v0.11.1...v0.11.2
[0.11.1]: https://github.com/s2a-open-technologies/openDox/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/s2a-open-technologies/openDox/compare/v0.10.7...v0.11.0
[0.10.6]: https://github.com/s2a-open-technologies/openDox/compare/v0.10.5...v0.10.6
[0.10.5]: https://github.com/s2a-open-technologies/openDox/compare/v0.10.4...v0.10.5
[0.10.4]: https://github.com/s2a-open-technologies/openDox/compare/v0.10.3...v0.10.4
[0.10.3]: https://github.com/s2a-open-technologies/openDox/compare/v0.10.2...v0.10.3
[0.10.2]: https://github.com/s2a-open-technologies/openDox/compare/v0.10.1...v0.10.2
[0.10.1]: https://github.com/s2a-open-technologies/openDox/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/s2a-open-technologies/openDox/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/s2a-open-technologies/openDox/compare/v0.8.3...v0.9.0
[0.8.3]: https://github.com/s2a-open-technologies/openDox/compare/v0.8.2...v0.8.3
[0.8.2]: https://github.com/s2a-open-technologies/openDox/compare/v0.1.0...v0.8.2
[0.8.0]: https://github.com/s2a-open-technologies/openDox/compare/v0.1.0...v0.8.0
[0.1.0]: https://github.com/s2a-open-technologies/openDox/releases/tag/v0.1.0