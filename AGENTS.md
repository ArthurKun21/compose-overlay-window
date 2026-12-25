# Repository guidance

## Build and verification

- Use JDK 17.
- Compile the library with `./gradlew :library:compileDebugKotlin`.
- **Fix all compilation warnings**, including pre-existing warnings. Check the build output and Gradle's
  `build/reports/problems/problems-report.html` when available. Rerun the affected compilation tasks
  with `--rerun-tasks` to verify the fixes.
- All four samples share application ID `io.github.arthurkun.floating.window`; installing one replaces another.
- Formatting: `./gradlew spotlessApply`.

## Library

- `:library` uses Kotlin explicit API mode. Shared Android settings live in `build-logic/convention`; dependency versions live in `gradle/libs.versions.toml`.
- Preserve the constraints in `ComposeAlignment.kt` during Compose upgrades. They prevent Material3 from pulling older transitive versions. Check the dialogs under `library/src/main/kotlin/androidx/compose/` for compatibility with internal Compose APIs.
- `CoreFloatingWindow` owns the lifecycle, recomposer, and `WindowManager` attachment. `hide()` retains the composition. During fade-out, `show()` must cancel removal, reuse the view, and reapply layout parameters. `close()` is permanent.
- The activity and service wrappers use distinct composition locals. Keep shared drag and keyboard behavior in `core`.

## Documentation and CI

- Edit navigation in `docs/.nav.yml`. Build with `uv run zensical build --clean`.
- After changing GitHub Actions dependencies, regenerate `.github/workflows/actions.lock` with `gh actions-lock`, then run `gh actions-lock --verify`.
