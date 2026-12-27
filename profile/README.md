**AIAIOWE is a trip switch for AI coding agents.** It stops the steps its rules flag before they run, or asks you first, and keeps a record you can check.

Asked before. On the record after.

| Repository | What it holds |
| :- | :- |
| [sensor](https://github.com/aiaiowe/sensor) | The program that runs on your machine and checks what Claude Code is about to do. Pre-release, open source. |
| [homebrew-tap](https://github.com/aiaiowe/homebrew-tap) | Installs the sensor on a Mac. |
| [trust](https://github.com/aiaiowe/trust) | The public keys that may accept our code, and the first signed commits to check it against. |
| [grc](https://github.com/aiaiowe/grc) | Our risk register and control assessments, gaps included. We hold no certificates. |
| [site](https://github.com/aiaiowe/site) | The source of [aiaiowe.uk](https://aiaiowe.uk), with a script that checks the live pages against it. |

AI agents write much of the code here. A person accepts every change to `main` with a hardware key. [Check that yourself](https://aiaiowe.uk/check/), read [how it is built](https://aiaiowe.uk/build-log/), or [report a security problem](https://github.com/aiaiowe/sensor/blob/main/SECURITY.md).
