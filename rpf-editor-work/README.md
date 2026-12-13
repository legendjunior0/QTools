# OpenIV RPF Editor Android 17 repair workspace

This branch is an isolated workspace for investigating the uploaded OpenIV RPF Editor APK. It does not change QTools `main` and is not part of the QTools application.

## Input

Place the original APK at:

`input/base.apk`

Do not commit signing keys, credentials, or personal data.

## Workflow

Run **RPF APK reverse-engineering** from the Actions tab (or push a change to `input/base.apk`). The workflow will:

- validate and inspect the APK;
- decode resources and manifest with apktool;
- decompile DEX to Java-like source with JADX;
- publish the analysis output as a workflow artifact.

This is an analysis pipeline, not an automatic repair or APK rebuild. A safe patch requires identifying the picker callback, URI handling, archive reader's seek requirements, and write-back path before changing code. The existing native libraries and large-file behavior must be preserved.
