# Ross Chestnut

I work on Linux systems and digital forensics. My current research asks how to move an investigation between machines while keeping case files verifiable.

## Current research

[**BlackArch DFIR Portable**](https://github.com/dw-rcdev/blackarch-dfir-portable) · A persistent, encrypted USB workstation for incident response on Intel and AMD PCs.

The first experiment is a case handoff. Create a SHA-256 inventory, change a copy of the case, and see which files were added, removed, or edited. The [walkthrough](https://github.com/dw-rcdev/blackarch-dfir-portable#try-a-case-handoff) runs on macOS and Linux with Python 3.

Next I’m testing whether a workstation can keep its own state across reboots while leaving attached disks untouched.
