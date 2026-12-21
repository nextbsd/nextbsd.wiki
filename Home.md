# NextBSD developer notes

**For help with NextBSD, see the [documentation](https://www.nextbsd.org/documentation/).**

This wiki is only for what doesn't belong in the documentation, such as notes for people working on NextBSD itself.

- [Testing the installer without a disk](Testing-the-Installer)
- [Release channels](Release-Channels): Continuous, Beta and the future Release channel; how the `beta` branches build and publish, switching on a computer, versions and build numbers
- [Minor version bump](Minor-Version-Bump): moving Continuous to 27.1.0, 27.2.0…: what changes in each repo, the build order, and the FreeBSD point-release move
- [FreeBSD point-release move: what broke in our patches](FreeBSD-Point-Release-Patches): how to rebase the kernel and world patches, the kinds of breakage, and each patch that needed fixing at 15.2
