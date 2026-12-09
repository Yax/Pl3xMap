# Pl3xMap fork (octacraft)

Our port of Pl3xMap to Fabric 26.4 for the octacraft server's web map (https://octamap.senhadri.pl/map/). Shared rules: `../CLAUDE.md`.
Full port notes (choices, checks, version bumps, draft upstream PRs): `../octacraft/research/pl3xmap/port.md`. Don't repeat them here.

- Remote: `origin` = https://github.com/Yax/Pl3xMap (SSH, plain git). Upstream project: `granny/Pl3xMap`, base `v3` (`9876e4b`);
  no `upstream` remote is set up here.
- Branch: `port/26.4-snapshot-10` (name kept; now on the 26.4 release). Commits: lowercase one-line messages, e.g. `update to <mc id>`.
- Build: `./gradlew :fabric:build` (Gradle wrapper, foojay provisions JDK 25 into `~/.gradle/jdks/`).
  Output: `fabric/build/libs/Pl3xMap-fabric-<mc id>-SNAPSHOT.jar.tmp` (the merged jar). Builds are not byte-reproducible: the hash differs each time.
- Deploy (from `../octacraft`): copy the jar to `research/pl3xmap/release/Pl3xMap-26.4-port.jar` (keep that name: `put-mod` uploads by
  file name), then `server/octacraft.sh put-mod research/pl3xmap/release/Pl3xMap-26.4-port.jar` + `restart`; Fabric API comes from `MODS`
  in `server/compose.yml`. Version bumps: `../octacraft/server/UPDATE.md` step 2. Record it in `../octacraft/server/DEPLOYED.md`.
- Start check: `./gradlew :fabric:runServer` does not work in this project, so check rendering with the harness instead:
  `../octacraft/research/pl3xmap/harness/run.sh <region dir> region 0 0 5 5` with `PL3XMAP_JAR=<built jar>` (all chunks of the region drawn).
