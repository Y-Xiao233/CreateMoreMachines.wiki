Set up your Gradle build script

### in ```build.gradle```
#### Repositories
```
repositories {
    //curse maven
    maven {
        url "https://www.cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }

    //catnip
    maven { url = "https://maven.createmod.net" }

    //registrate
    maven { url = "https://maven.ithundxr.dev/snapshots" }

    // NeoForge config api port, needed by ponder
    maven { url = "https://raw.githubusercontent.com/Fuzss/modresources/main/maven" }
}
```

#### Dependencies
```
dependencies{
    //create
    implementation "curse.maven:create-328085:7408951"

    //registrate
    jarJar(implementation("com.tterrag.registrate:Registrate:$registrate_version"))

    //flywheel
    compileOnly("dev.engine-room.flywheel:flywheel-neoforge-api-$minecraft_version:$flywheel_version")
    runtimeOnly(jarJar("dev.engine-room.flywheel:flywheel-neoforge-$minecraft_version:$flywheel_version") {
        version {
            strictly "[1.0,2.0)"
            prefer flywheel_version
        }
    })

    //vanillin
    runtimeOnly("dev.engine-room.vanillin:vanillin-neoforge-$minecraft_version:$vanillin_version")

    //ponder
    implementation(jarJar("net.createmod.ponder:ponder-neoforge:$ponder_version+mc$minecraft_version") {
        version {
            strictly "[$ponder_version+mc$minecraft_version,)"
            prefer "$ponder_version+mc$minecraft_version"
        }
    })

    //Create More Machines
    implementation "curse.maven:create-more-machines-1478956:7948052"
}
```
### Rerun the Gradle Commands