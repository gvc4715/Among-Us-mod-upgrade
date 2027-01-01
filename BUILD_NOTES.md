# Build status

The CI workflow compiles the upgraded Frida agent script and publishes it as an Actions artifact. This source project is not a standalone Android Gradle app. Creating an installable APK additionally requires a compatible base Among Us APK supplied by the device owner; the repository does not contain one.

The CI workflow now creates the dist folder before dependency installation so the Frida compile hook can write its output.
