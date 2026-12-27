# Reporting a security problem

**Please do not open a public issue for a security problem.**

Report it privately in one of these ways:

- On GitHub: open the **Security** tab of this repository and choose **Report a vulnerability**.
- Without GitHub: email <support@evolveperf.com> with "Evolve Explorer security" in the subject.

Please do not post it on Discord either.

Please include:

- what an attacker could do, and what they need for it (for example a prepared file, or a program that already runs on the PC)
- the steps to reproduce it
- your Windows version and the Evolve Explorer version

Please check first that the problem still happens in the newest version from [Releases](https://github.com/evolveperformance/evolve-explorer/releases). Security fixes go into the newest version only.

## How updates are protected

An installed copy only installs an update whose description is signed with the project's private key and whose Setup file has exactly the size and SHA-256 named there. A way around that check is a security problem.
