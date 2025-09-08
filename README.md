## Python Wheels

This release-only project contains pre-built wheels from Python projects that either build incorrectly on certain platforms or don't support them.

To release a new set of wheels:

1. Build wheels on target platform and copy to wheels/ (.gitignore'd)
2. Create a new release on this project and attach them to it
