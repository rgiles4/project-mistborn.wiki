# Welcome

Forge API Reference: https://docs.minecraftforge.net/en/1.20.x/gettingstarted/

## Setting up the Development Environment

1. Install JDK 17. It must be a 64-bit JVM. Using 32-Bit causes issues with ForgeGradle.
1. Choose your API of Choice (Forge API supports IntelliJ and Eclipse best since they're built for Java, but VSCode also works).
    1. VSCode requires the 'Java' and 'Gradle for Java' extensions.
1. Generate run configs.
    1. Eclipse: Run genEclipseRuns task.
    1. IntelliJ: Run genIntellijRuns (See API reference for debugging).
    1. VSCode: Click on Gradle sidebar menu -> Tasks -> Build Setup -> Run genVSCodeRuns.

## Development Resources

### Versioning

This project is going to make use of Maven Versioning as per Minecraft standard. The version number will have 4 places.

First Place: Major Version Release. This will remain as 1.0 once the mod is fully released and will be changed only if there is an overhaul.

Second Place: Major Change/Feature. This is where we will identify the release of a major addition to the mod and its functionality

Third Place: Minor Change/Feature. This will be used to identify patches, fixes, and minor addons that are unlikely to deeply effect the core functions of the mod.

Fourth Place: Build version. This is where we will identify how many times the mod has been built before the next minor/major release. This identifier is strictly for development purposes and will not be used when releasing a version of the mod.