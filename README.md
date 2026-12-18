# THE NIGHTMARE

**Purpose:** a local, human-supervised AI knowledge and evaluation harness intended to develop specialist expertise for the separate [3D Mega Hub](https://github.com/davealone69-gif/3d-mega-hub) project, especially 3D rendering, shaders, materials and photorealistic avatar creation.

**Important distinction:** this project does not currently fine-tune foundation-model weights. It uses a local LLM with a controlled, versioned knowledge library, specialist worker roles, evaluation/review records and repeatable harness workflows. Adding examples or freezing a library is not the same as training model weights.

## Current GitHub state — 2026-12-19

The default `main` branch is currently documentation-only. This README was refreshed in commit `98f616db9549bf5c7c543685c9e7c304ee2c5b21`; the implementation branches are now one documentation commit behind main. The implementation exists on separate branches and has **not** been merged into `main`.

| Branch | Comparison with main | Contents observed |
|---|---:|---|
| `arena/32a30ba2-the-nightmare` | 25 commits ahead, 1 behind | Python local harness, tests, frozen-library tools, human-review queue, portable export, Android client, specialist profiles and training-example storage. |
| `feature/android-native-conversion` | 63 commits ahead, 1 behind | Python harness, Android client, Android CI workflow, and an additional `nightmare/` core package with its own tests. |
| `main` | Default branch | README only at the time of inspection. |

- [PR #2: Integrate Android-native Nightmare implementation](https://github.com/davealone69-gif/The-nightmare-/pull/2) is open from `feature/android-native-conversion` to `main`.
- [PR #1: NIGHTMARE v0.3 contract and reset changes](https://github.com/davealone69-gif/The-nightmare-/pull/1) is open against `feature/android-native-conversion`, not main.
- The two implementation branches are not identical. Do not assume one is a clean superset of the other or merge them without reviewing their different source and test sets.

## Intended relationship to 3D Mega Hub

THE NIGHTMARE is a separate project. Its intended role is to develop and evaluate specialist knowledge that may help work on 3D Mega Hub. The roadmap explicitly keeps repositories, packages, app storage, builds, installations and release lifecycles independent. No direct app-to-app integration is established by the roadmap.

The long-term image-evaluation specification is a proposal, not proof that an image detector, image-quality evaluator or autonomous correction system exists. The current text harness cannot inspect a rendered 3D scene or certify avatar quality.

## Implemented source on the reviewed branches

### Python harness

The `arena/32a30ba2-the-nightmare` branch contains a three-role Retriever → Analyst → Formatter workflow using a configurable OpenAI-compatible local model endpoint (default Ollama loopback URL). Source includes:

- Frozen, read-only text knowledge libraries with SHA-256 manifests and a pinned snapshot ID.
- Retrieval with stable source IDs and explicit cited/uncited/invalid/abstention outcomes.
- A local human-review queue with separate monitor journals and human approve/reject/edit records.
- A declared in-process reset/replay audit. It does not inspect hidden model-server or operating-system state.
- Portable project export with source filtering and conservative secret scanning.
- Unit-test source using a local mock HTTP server.

Citation-ID validation does not prove every factual claim is correct. Worker confidence is not calibrated. The local review queue is not a cryptographically tamper-proof audit system.

### Android client

The implementation branches contain a native Kotlin Android client intended for private, local-only use. Its source includes task execution, library freeze/import and validation, settings import, review records and portable project export. It is designed to call an OpenAI-compatible Ollama server on loopback, without a cloud fallback.

The Android build guide on the implementation branch specifies:

- Minimum Android API 26; compile/target API 37.
- Debug APK build from the `android/` directory using `./gradlew assembleDebug`.
- Default local Ollama endpoint `http://127.0.0.1:11434/v1`.
- Private debug use only; no public release-signing setup.

## Honest verification status

| Area | Status | Evidence boundary |
|---|---|---|
| Python and Android source presence | **REAL + VERIFIED (repository inspection)** | Source files and test files exist on the named implementation branches. |
| Frozen-library, citation and review design | **PARTIAL** | Implemented source exists; source-level controls have explicit limits. |
| Mock-based test suite | **UNVERIFIED in this review** | Test files exist. No current branch test run was executed during this repository review. |
| Real local LLM / Ollama response | **UNVERIFIED** | Branch README says no real-model Phase 3 run has been verified. |
| Owner's Termux test | **UNVERIFIED** | The branch README explicitly leaves the real Termux run to the owner. |
| Android debug APK build | **UNVERIFIED in this review** | Build instructions and wrapper exist; no fresh build result was obtained. |
| Android emulator install/launch | **UNVERIFIED in this review** | Workflow source includes an emulator smoke job; no exact-head successful run was verified here. |
| Samsung Galaxy S24 install/runtime | **UNVERIFIED** | No physical-device evidence was found in this review. |
| Foundation-model weight training/fine-tuning | **MISSING** | The harness uses an existing local model; it does not update model weights. |
| Image/3D scene evaluation engine | **MISSING** | The broader evaluator remains a proposal, not an implemented production capability. |
| Integration with 3D Mega Hub | **MISSING** | The projects remain separate; no live integration is implemented. |

## Run instructions

### Python harness

On an implementation branch, install no third-party Python packages for the standard-library harness. Start a local Ollama-compatible server and run from the repository root:

```sh
./run.sh --model llama3.2:1b 'Repeat exactly this token: NIGHTMARE_PHASE2_OK'
python3 -m unittest discover -s tests -v
```

The default endpoint is `http://127.0.0.1:11434/v1`. The configured runtime data directory and frozen library are external to the source tree. Follow the branch README before freezing, repinning or replacing an existing library.

### Android client

```sh
cd android
./gradlew assembleDebug
```

The output is `android/app/build/outputs/apk/debug/app-debug.apk`. This is a debug APK, not a production-signed release. Install and exercise it on the target phone before claiming phone verification.

## Next steps

1. Review PR #2 and the separate `arena/32a30ba2-the-nightmare` branch; decide which implementation line should become canonical.
2. Reconcile the differing specialist/core modules and tests without force-pushing or discarding work.
3. Run the Python tests on the selected exact commit.
4. Run the real local Ollama workflow in Termux and record logs plus source/model identity.
5. Build the Android debug APK on the exact selected commit, run the emulator smoke, then perform a separate Samsung S24 install/runtime test.
6. Keep the proposed image-evaluation specification separate until a real detector, evidence-backed tests and human approval workflow exist.

## Project guardrails

- Keep THE NIGHTMARE independent from 3D Mega Hub.
- Do not call library updates or example storage "LLM training".
- Do not claim model-weight changes unless a real training backend and resulting model artifact are demonstrated.
- Do not label emulator evidence as Samsung phone evidence.
- Never claim a build, test, deployment or release passed without exact-commit evidence.
- Use **REAL + VERIFIED**, **UNVERIFIED**, **PARTIAL**, **MISSING**, or **BLOCKED** only when supported by evidence.
