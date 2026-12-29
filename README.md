# Sapling: Source-Assembled Portable Linux/Gnu

## Design Goals
1. Everything from source.
    - All programs build from auditable sources, bootstrapped from a small hex0 seed that's possible to read and understand. 
2. Reproducibility over speed.
    - It should be trivial to configure and build one's system with a few simple commands. A large list of manually executed steps is not sufficient for a system to be 'reproducible'.
3. The user is smart, don't hide things from them.
    - No section of the installation process should be swept under the rug for the sake of simplicity.
4. Getting new software should not be hard.
    - If one has a package definition, it should take one command to install it. If one has the correct source files, network should not be required.
5. Everything configurable is plain text, and easy to edit.
    - A basic text editor like vi or nano should be sufficient to configure all programs and create declarative package management.

## License

Copyright (C) 2026 The Sapling OS contributors

[CC BY-SA 4.0](LICENSE), except:
- The Victor Mono Nerd Font in `src/fonts/` is under the SIL Open Font License 1.1, see [VictorMono-LICENSE.txt](src/fonts/VictorMono-LICENSE.txt).
- The commands in the glibc example in `src/system_usage/graft.md` are based on the Linux From Scratch book and used under the MIT License, see [LICENSE.lfs](LICENSE.lfs).
