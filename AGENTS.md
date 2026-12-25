# Groceries iOS

## Agent scope (parent `../AGENTS.md`)

**Writes:** Only this repository, per the active spec or user request. Do not change sibling client or service source unless the spec instructs you to.

**Reads:** Read this repo and `/specs/` as needed without asking first. Ask before unrelated repositories or credential files.

**Tasks:** Spec execution, review, explore, and plan follow the **task types** and **read vs write scope** in the monorepo root `AGENTS.md`.

---

Follow the parent project rules and the active spec:
`../specs/ios-first-test-follow-up.md`.

This repository packages the existing Groceries client for personal iPhone testing.
Keep the React UI and API contracts in their existing repositories. Do not add native UI,
change authentication, or modify sibling source files as part of this proof of concept.

## Authorized workflow

Run each command from the repository specified by the active spec, one repository at a time.

- `npm install --cache .npm-cache`
- `npm run copy:web`
- `npx cap add ios`
- `npm run sync:ios`
- `node --check scripts/copy-web.mjs`
- `xcodebuild -project ios/App/App.xcodeproj -scheme App -configuration Debug -sdk iphoneos -destination 'generic/platform=iOS' -derivedDataPath .build CODE_SIGNING_ALLOWED=NO build`
- `npm run open:ios`
- Read-only dependency, Git status, generated-output, build, and device checks needed to verify the spec.
- Development signing, build, installation, and launch on Chris's paired iPhone, as authorized by the spec.

`node_modules/`, `.npm-cache/`, `.build/`, `www/`, and Capacitor-generated native assets are build outputs.
The `ios/` source tree comes from the Capacitor 8 Swift Package Manager template.
Only development signing settings may be hand-edited in the generated Xcode project.

Use the production API: `https://cjb-groceries.herokuapp.com`.
The user enters credentials and performs the production-data smoke test.
Do not store credentials, commit, push, or publish without further instructions.
