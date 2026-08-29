# FileMind — releases

Download builds of **FileMind**, a local-first tool for finding, renaming and
asking questions about a library of PDFs. Everything runs on your own machine.

**[filemind.app](https://filemind.app)** is the place to start — what it does,
who it is for, and how to get on the beta list.

This repository holds **binaries and update manifests only**. There is no source
code here. It exists as a separate public repository so the desktop app's
auto-updater can read the release feed without a token.

---

## Installing

Grab the latest `FileMind-Setup-<version>.exe` from
[Releases](../../releases) and run it. Windows x64. No Python, no other
dependencies — everything the app needs is inside the installer, which is why it
is large (~1.1 GB).

### Windows will warn you, and here is exactly what it says

The beta is **not code-signed yet**, so Windows treats it as an unknown
application. This is expected. Signing is deliberately deferred until the beta
tells us whether to build the company around this — a certificate does not
remove these prompts on day one anyway, it only fades them as an app accrues
download reputation.

You will see up to three prompts:

1. **The browser** may warn that the file "isn't commonly downloaded". Choose
   **Keep**.
2. **"Windows protected your PC"** (SmartScreen). Click **More info**, then
   **Run anyway**. The *More info* link is easy to miss — it is small text above
   the button.
3. **User Account Control** will show the publisher as **Unknown**. Choose
   **Yes**.

If you would rather not click through warnings on an unsigned build, that is a
completely reasonable call — reply to your invite and say so. That is useful
feedback in itself.

---

## Beta builds

Beta releases are tagged with a `-beta` suffix and marked **pre-release**. The
in-app updater does not offer pre-releases to people on a stable build, so you
only receive them if you installed one deliberately.

Each release lists what changed and what is known to be broken.

---

## Your data

FileMind processes your PDFs locally. No document text, no filenames and no
library contents are sent anywhere by the app. The only network calls it makes
are ones you turn on: bibliographic lookups (Crossref, arXiv) when it is
identifying a paper, a cloud LLM if you configure one instead of a local model,
and a check against this repository for updates.

---

## Something broken?

Reply to your beta invite, or use **Help → Send feedback** in the app.

Bug reports and feature requests are tracked privately. This repository does not
accept issues or pull requests — it is a distribution point, not a codebase.
