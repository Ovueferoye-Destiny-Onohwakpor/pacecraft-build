# cinepulse-build

Build-only repo for **CinePulse Studio**. Google AI Studio syncs its own repo (`cinepulse`);
this repo checks that code out and builds the Android APK. AI Studio never touches this repo,
so the build setup can't be overwritten.

```
AI Studio  --syncs-->  cinepulse (source)  --read-only token-->  cinepulse-build (this repo)  -->  APK
```

## One-time setup

1. **Firebase:** add the signing fingerprint `96:78:79:BD:35:E0:BF:B8:7E:7D:59:00:A7:D6:9E:2A:BF:DC:52:AC`
   (Project settings > your Android app > Add fingerprint), then download a fresh `google-services.json`.
2. **Token:** GitHub > profile photo > Settings > Developer settings > Personal access tokens >
   Fine-grained tokens > Generate new token.
   - Repository access: **Only select repositories** > `cinepulse`
   - Repository permissions: **Contents: Read-only**
   - Set an expiry (max 1 year) and put a reminder in your calendar. Copy the token; it is shown once.
3. **Secrets:** this repo > Settings > Secrets and variables > Actions > New repository secret:

   | Name | Value |
   |---|---|
   | `SOURCE_REPO_TOKEN` | the token from step 2 |
   | `GOOGLE_SERVICES_JSON` | full contents of the file from step 1 |
   | `DEBUG_KEYSTORE_BASE64` | contents of `debug_keystore_base64.txt`, one line |

4. **First run:** Actions > Build CinePulse > Run workflow (ref `main`).

## Using it

- **Automatic:** every 3 hours it looks for a new commit in `cinepulse` and builds it if it hasn't
  been built. Edit the `cron:` line in `.github/workflows/build.yml` to change this.
- **Manual:** Run workflow always builds. Set `ref` to a branch, tag or full commit SHA to build an
  older known-good version when the newest AI Studio commit is broken.
- **Output:** the APK is under **Artifacts** on the run page, named with the source commit.
- A commit that was attempted (pass or fail) is not retried automatically. After fixing a secret or
  token, click **Run workflow**.

## Overlay (rarely needed)

Files placed in `overlay/` are copied over the source before building (same paths). Use it only for a
build-time fix AI Studio would otherwise overwrite, e.g. `overlay/gradle.properties`. Leave it empty
otherwise. Don't put anything else in this repo's root that you'd expect to reach the source.

## Rules

1. Never commit to `cinepulse` yourself; AI Studio owns it.
2. Update `GOOGLE_SERVICES_JSON` whenever Firebase changes (new fingerprint, package or project).
3. Never change `DEBUG_KEYSTORE_BASE64`: a new key changes the SHA-1, breaking in-place updates and Google Sign-In.
4. The debug key is for debug/sideloaded builds only. Never use it for Play.

## When a build fails

Open the failed run > the failed step > copy the first line starting with `e:` or `* What went wrong:`
and a few lines around it. Warnings in the **Prepare google-services.json**, **Prepare debug keystore**
and **Check signing fingerprint** steps explain the usual secret problems in plain words.
