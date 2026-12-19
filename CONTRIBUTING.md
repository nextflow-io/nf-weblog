# nf-weblog

Contributions are welcome. Fork [this repository](https://github.com/nextflow-io/nf-weblog) and open a pull request to propose changes. Consider submitting an [issue](https://github.com/nextflow-io/nf-weblog/issues/new) to discuss any proposed changes with the maintainers before submitting a pull request.

## Development

In VS Code with Docker and the Dev Containers extension, open this repository
and run **Dev Containers: Reopen in Container**. The container includes JDK 21,
Nextflow 25.10.9, Make and Python 3. Use the checked-in Gradle wrapper.
You can also run the same commands with a local toolchain.

Run the unit tests, build the plugin ZIP and install it locally:

```bash
make test assemble install
```

Start the test endpoint in one terminal:

```bash
./echo.py
```

In a second terminal in the same environment, run the test workflow twice
from the repository root:

```bash
nextflow run nf-weblog-test/ -plugins "nf-weblog@$(cat VERSION)"
nextflow run nf-weblog-test/ -plugins "nf-weblog@$(cat VERSION)" -resume
```

Look for `process_completed` on the first run and `process_cached` on resume
in the endpoint output. The test workflow enables `weblog.includeCached`.
Stop the endpoint with Ctrl+C.

To preview the release tasks without publishing or providing a registry token:

```bash
./gradlew --dry-run releasePluginIfNotExists
```

## Publishing

Follow these steps to package, upload, and publish the plugin:

1. Update the [version file](./VERSION).

2. Update the [changelog](./CHANGELOG.md).

3. Run `make release` to build and publish the plugin.

4. Make a [GitHub release](https://github.com/nextflow-io/nf-weblog/releases).
