# Aquarius Shift

Practice debugging with small, fictional projects from [kumbha.tech](https://kumbha.tech). Each lab starts with a working example and a few open audit tickets. Pick any topic and work at your own pace.

## Choose a lab

| Area | Assignment |
| --- | --- |
| Git | [Paper Harbor](https://github.com/Aquarius-shift/lab-git-secret-and-binary-history) · Review a release after a cleanup. |
| Databases | [Storefront images](https://github.com/Aquarius-shift/lab-db-buffer-blobs) · Investigate slow catalog responses. |
| Authentication | [Account sessions](https://github.com/Aquarius-shift/lab-auth-session-jwt-splitbrain) · Check what happens after sign-out. |
| Authorization | [Task and shop permissions](https://github.com/Aquarius-shift/lab-auth-idor-and-missing-rbac) · Test the boundaries between accounts. |
| AI engineering | [Subtask generator](https://github.com/Aquarius-shift/lab-ai-retired-model-comma-split) · Diagnose unreliable output from a simulated provider. |
| Frontend | [Weather card](https://github.com/Aquarius-shift/lab-react-leaked-key-dom-mutation) · Review a search experience before release. |
| Embedded systems | [Track Finch](https://github.com/Aquarius-shift/lab-embedded-timer0-pwm-and-fake-iot) · Measure a robot's stopping time on a simulated bench. |
| Packaging | [Copper Kite](https://github.com/Aquarius-shift/lab-repo-packaging-and-eol-deps) · Prepare a reproducible source distribution. |

## How to practice

1. Select **Use this template** to create your own copy. For the Git history lab, follow its full-clone instructions instead.
2. Read the README and audit brief. Run the happy path first, then reproduce each reported symptom.
3. Fix one ticket at a time. Keep the tests intact and rerun the complete suite before you finish.
4. Explain the cause, the evidence and how you would prevent a regression.

These projects contain intentional defects. Work locally with synthetic data. Keep credentials, production services and real hardware out of the exercises. Please keep solutions in your own copy so others can investigate independently.
