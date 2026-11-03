# Cumulative training publication — November 2, 2026

The cumulative-session update is merged in [PR #80](https://github.com/bartytime4life/Intelligent-DVR-Tool/pull/80).
The Wiki's generated guides and public images are synchronized to source commit
[`7a4261df0de8f2513bbbf02a19ba05d38d3ac4ee`](https://github.com/bartytime4life/Intelligent-DVR-Tool/commit/7a4261df0de8f2513bbbf02a19ba05d38d3ac4ee).
The merged file tree matches the tested final PR head `87ba50353afd0be0b6668834d2e9f2c60c530efb`.

## Operator information

- [Guided training](https://github.com/bartytime4life/Intelligent-DVR-Tool/wiki/Guided-training) explains named camera views, repeated sessions, confirmation, fresh checks and storage limits.
- [Mac setup](https://github.com/bartytime4life/Intelligent-DVR-Tool/wiki/Mac-setup) includes update and browser-evidence preservation guidance.
- [Verification record](https://github.com/bartytime4life/Intelligent-DVR-Tool/blob/7a4261df0de8f2513bbbf02a19ba05d38d3ac4ee/docs/verification/cumulative-training-2026-11-02/README.md) preserves the initial and publication test scopes.
- [Machine-readable results](https://github.com/bartytime4life/Intelligent-DVR-Tool/blob/7a4261df0de8f2513bbbf02a19ba05d38d3ac4ee/docs/verification/cumulative-training-2026-11-02/summary.json) and [source fingerprints](https://github.com/bartytime4life/Intelligent-DVR-Tool/blob/7a4261df0de8f2513bbbf02a19ba05d38d3ac4ee/docs/verification/cumulative-training-2026-11-02/source-hashes.json) identify the tested code.

## Local software evidence

The recorded macOS arm64 run used Python 3.12.15 and Node.js 22.23.3. It passed
324 frontend tests, 337 native tests, four packaging tests and three generated-camera
training browser scenarios. The native suite's 114 platform/dependency skips out
of 451 total remain explicitly reported. Documentation and Wiki checks also passed.
The tested application code is commit `870e5f09fc7346ab7b73a00683db0d533a41c3d5`;
later publication changes integrate the already-merged map fix and give the full
serial browser job a thirty-minute budget.

## GitHub checks before merge

All 16 final-head check runs succeeded. The list includes the push and
pull-request workflows for the same source head; these are job results, not
independent accuracy measurements. Individual job logs retain their platform-specific
case counts and skips. [PR checks](https://github.com/bartytime4life/Intelligent-DVR-Tool/pull/80/checks).

| Job and exact evidence link | Result |
| --- | --- |
| [tested-kit](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555585956/job/125654212570) | success |
| [tested-kit](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555581686/job/125654197924) | success |
| [install (windows-latest)](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555581686/job/125653762480) | success |
| [install (ubuntu-24.04)](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555581686/job/125653762460) | success |
| [install (ubuntu-24.04)](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555585956/job/125653753818) | success |
| [install (windows-latest)](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555585956/job/125653753754) | success |
| [facility-browser](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555586101/job/125653564605) | success |
| [apple-silicon](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555586033/job/125653564531) | success |
| [package](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555585956/job/125653564386) | success |
| [validate (ubuntu-latest)](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555585920/job/125653564031) | success |
| [validate (windows-latest)](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555585920/job/125653563669) | success |
| [package](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555581686/job/125653551397) | success |
| [validate (ubuntu-latest)](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555581756/job/125653550705) | success |
| [facility-browser](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555581802/job/125653550456) | success |
| [apple-silicon](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555581689/job/125653550247) | success |
| [validate (windows-latest)](https://github.com/bartytime4life/Intelligent-DVR-Tool/actions/runs/41555581756/job/125653550140) | success |

## Boundaries

The new screenshots and browser results use generated input and synthetic ONNX
models. Repeated sessions tune a person-presence threshold, not neural-network
weights. These results do not establish physical-camera recognition quality,
face-match quality, GPU performance or 100-camera capacity. No owner recording,
template, credential, private browser history or runtime backup is published.

Existing dated evidence and Wiki history are retained. This report records the
accepted source and pre-merge checks; later main-branch runs have their own history.
