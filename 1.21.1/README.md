# Cave Dweller (NeoForge Port — 1.21.1)

Self-contained NeoForge build of Cave Dweller Evolved for **Minecraft 1.21.1**.
Backported from the 1.21.10 port in [`../1.21.10/`](../1.21.10/), with GeckoLib 4 client code from [`../1.20.1/`](../1.20.1/).

## Requirements

- Minecraft **1.21.1**
- NeoForge **21.1.0+** (built against 21.1.268)
- GeckoLib **4.6+** (NeoForge, built against 4.9.5)
- Java **21**

## Building from source

```bash
./gradlew build
# Output: build/libs/cave_dweller-1.6.4-neoforge-1.21.1.jar
```

The Gradle wrapper is included; JDK 21 is provisioned automatically via the
foojay toolchain resolver (any JDK 17+ is enough to launch Gradle). GeckoLib
resolves from its maven repository.

## License

MIT, preserved from upstream. See `../LICENSE`.
