# Building and Publishing

For working on StructureKit itself. Requires **JDK 25**.

## Modules
| Module | What |
|---|---|
| `structurekit` | the library. `api` is public; `internal` may change in any release |
| `structurekit-example` | example mod using only the public API; one class per feature |
| `structurekit-testmod` | a second mod injecting into the same pools (cross-mod checks); only on the `testmod` branch |

## Commands

```
./gradlew build                                   # compile, tests, checkServerSafe
./gradlew :structurekit:test                      # library unit tests (no Minecraft bootstrap)
./gradlew :structurekit:test --tests "*NbtBlueprintTest"
./gradlew :structurekit-example:runClient         # dev client with the example mod
./gradlew :structurekit-testmod:runClient         # testmod branch: library + example + test mod
./gradlew :structurekit-testmod:runServer         # testmod branch: dedicated server (accept the EULA in run/eula.txt first)
```

The test mod lives on the `testmod` branch; `settings.gradle` includes it only when its folder exists, so `main`
builds without it.

```
```

`build/libs` of each module contains only the current version's jars (`<name>-<version>.jar`, `-sources`, and
`-javadoc` for the library); jars of other versions are deleted by the `deleteStaleJars` task. The version lives in
`gradle.properties`. The release jar to ship or depend on is `structurekit/build/libs/structurekit-<version>.jar`.

## Publishing the library

| Target | Command |
|---|---|
| your local Maven (`~/.m2`) | `./gradlew :structurekit:publishToMavenLocal` |
| a folder to inspect or upload (`build/repo`) | `./gradlew :structurekit:publishMavenJavaPublicationToBuildRepoRepository` |
| a remote Maven repository | set `MAVEN_URL`, `MAVEN_USERNAME`, `MAVEN_PASSWORD` (or the Gradle properties `structurekitMavenUrl`, `structurekitMavenUser`, `structurekitMavenPassword`), then `./gradlew :structurekit:publish` |

The publication `dev.goshi:structurekit:<version>` contains the jar, sources, a Javadoc jar (class and method listing of the public API) and a POM with
the MIT license.

## Tests worth knowing
- `DeterminismTest`, `ClippingTest`: the pure-function and chunk-order guarantees.
- `RoomGeneratorTest`: room invariants over many seeds.
- `NbtBlueprintTest`: `.nbt` import on a real vanilla template and synthetic ones.
- `DocSnippetsTest` (example module): compiles the code of this wiki. Change it together with the wiki.
- The source code has no comments by project convention; the wiki is the documentation.
- `QuickStartTest` (example module): the README quick start, verbatim.

## Publishing this wiki
The pages live in the repository's `wiki/` folder. GitHub wikis are a separate git repository:

```
git clone https://github.com/<owner>/<repo>.wiki.git
cp wiki/*.md <repo>.wiki/
cd <repo>.wiki && git add . && git commit -m "Update wiki" && git push
```
(Enable the wiki in the repository settings and create any first page in the browser once, so the wiki repository exists.)
