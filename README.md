# GrovePi Spec

Java specification interfaces and device wrappers for Grove sensors connected to a Raspberry Pi via the GrovePi board. Defines the abstract API (`GrovePi`, `GroveDigitalIn`, `GroveAnalogIn`, `GroveTemperatureAndHumiditySensor`, …); concrete I/O is provided by a separate runtime artifact (typically `grovepi-pi4j`).

**Group ID:** `pt.paradigmshift.iot`
**Artifact ID:** `grovepi-spec`
**Current version:** `0.5.0`
**License:** [MIT](LICENSE) — see also [NOTICE](NOTICE) for the provenance chain.

---

## Origin

This artifact is a **vendored copy** of third-party MIT-licensed code. ParadigmShift hosts the artifact on its Maven repository so the StoneFlux ecosystem does not depend on third-party Maven hosts that may become unavailable.

Provenance chain:

| Stage | Source | Coordinates |
|---|---|---|
| Original GrovePi platform | [DexterInd/GrovePi](https://github.com/DexterInd/GrovePi) © 2019 Dexter Industries | (Python / firmware) |
| Java port | [yafna](https://github.com/yafna) | `com.github.yafna.raspberry:grovepi-spec:0.5.0` |
| ParadigmShift repackage | [paradigmshift.pt](https://www.paradigmshift.pt) | `pt.paradigmshift.iot:grovepi-spec:0.5.0` |

The Java packages remain `com.github.yafna.raspberry.grovepi.*` so existing consumers can switch by changing only their Maven coordinates — no source-level changes required. The MIT licence is preserved in [LICENSE](LICENSE) verbatim; ParadigmShift makes no additional licensing claim.

---

## Usage

Add to your `pom.xml`:

```xml
<repositories>
    <repository>
        <id>paradigmshift-repository</id>
        <name>ParadigmShift Repository</name>
        <url>https://maven.paradigmshift.pt/releases</url>
    </repository>
</repositories>

<dependencies>
    <!-- Spec only — pair with a runtime implementation such as grovepi-pi4j. -->
    <dependency>
        <groupId>pt.paradigmshift.iot</groupId>
        <artifactId>grovepi-spec</artifactId>
        <version>0.5.0</version>
    </dependency>
</dependencies>
```

This artifact contains only interfaces and device wrappers. To actually drive a board, depend on a concrete implementation (for example `pt.paradigmshift.iot:grovepi-pi4j`) and create a single shared `GrovePi` instance:

```java
GrovePi grovePi = new GrovePi4J();

GroveTemperatureAndHumiditySensor dht =
    new GroveTemperatureAndHumiditySensor(grovePi, 4,
        GroveTemperatureAndHumiditySensor.Type.DHT11);

GroveDigitalOut led = grovePi.getDigitalOut(4);
```

> **Important:** create at most one `GrovePi` per process and share it across every device. Multiple instances cause collisions on the underlying I²C bus.

---

## Building

Requires Java 17 and Maven 3.6+.

```bash
mvn verify    # compile + (no tests yet)
mvn package   # produces JAR, sources JAR, and Javadoc JAR
mvn deploy    # publish to maven.paradigmshift.pt (requires REPOSILITE_TOKEN)
```

## Releasing

Push a version tag — the GitHub Actions CI workflow builds and deploys automatically:

```bash
git tag v0.5.0
git push origin v0.5.0
```

---

## License

MIT — see [LICENSE](LICENSE). Original copyright © 2019 Dexter Industries; Java port by yafna; repackaged for the ParadigmShift ecosystem (see [NOTICE](NOTICE)).
