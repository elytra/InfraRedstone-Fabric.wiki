InfraRedstone is hosted on the Elytra maven. To add InfraRedstone to a project, add this to your repositories in build.gradle: 
```gradle
maven {
    url 'https://repo.elytradev.com/'
}
```
Then, in your build.gradle dependencies, add this, adjusted to the proper version:
```gradle
modCompile 'com.elytradev.infraredstone-fabric:master-19w02a-1.0.1.34'
```
Lastly, run `gradlew <your IDE's setup task>` from your command line, and InfraRedstone should be ready to develop with!

Note: InfraRedstone maven builds are versioned per-commit. To see the latest build number, check the maven badge:
![Maven version](https://img.shields.io/maven-metadata/v/https/repo.elytradev.com/com/elytradev/infraredstone-fabric/maven-metadata.xml.svg)