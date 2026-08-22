FluentStorage has a large suite of automated tests that run against all enabled providers. Users can prepare a YAML file with the config settings required to connect to their chosen cloud(s), and the automated test suite will be run against those providers.

## Code structure

- Unit tests are in the `FluentStorage.Tests.Unit` NS.
- Integration tests are in the `FluentStorage.Tests.Integration` NS.
- The main `IStore` integration test suite is in the `FluentStorage.Tests.Integration.Storage.TestSuite` NS and is split across multiple files, each containing a related group of tests (file transfer, directory transfer, metadata, streaming, etc.).

## Running the tests

1. Download the FluentStorage repository locally.
1. Copy the YAML template `fluentstorage.yaml.template` in the project root to create a new file named `fluentstorage.yaml`.
1. Edit `fluentstorage.yaml` and fill in the connection details for the providers you want to test.
1. Any provider with missing or incomplete configuration will throw errors indicating the settings it needs.
1. Build the solution.
1. Run the integration tests under `FluentStorage.Tests.Integration.Storage.*` corresponding to your storage provider.

## Provider test coverage

**Please contribute to this by running the test suite against your chosen provider!**

<table>
    <thead>
        <tr>
            <th>Provider</th>
            <th>Integration tests passing</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Local Disk</td>
            <td>✔️ Extremely well tested (100% test cases passing)</td>
        </tr>
        <tr>
            <td>Memory Store</td>
            <td>✔️ Extremely well tested (95% test cases passing)</td>
        </tr>
        <tr>
            <td>FTP</td>
            <td>⚠️ Not tested recently</td>
        </tr>
        <tr>
            <td>SFTP</td>
            <td>✔️ Extremely well tested (95% test cases passing)</td>
        </tr>
        <tr>
            <td>Azure Blobs</td>
            <td>⚠️ Not tested recently</td>
        </tr>
        <tr>
            <td>Azure Files</td>
            <td>⚠️ Not tested recently</td>
        </tr>
        <tr>
            <td>Azure Data Lake</td>
            <td>⚠️ Not tested recently</td>
        </tr>
        <tr>
            <td>Azure KeyVault</td>
            <td>⚠️ Not tested recently</td>
        </tr>
        <tr>
            <td>AWS S3</td>
            <td>⚠️ Not tested recently</td>
        </tr>
        <tr>
            <td>Google Cloud Storage</td>
            <td>⚠️ Not tested recently</td>
        </tr>
        <tr>
            <td>Cloudflare R2</td>
            <td>⚠️ Not tested recently</td>
        </tr>
        <tr>
            <td>DigitalOcean Spaces</td>
            <td>⚠️ Not tested recently</td>
        </tr>
        <tr>
            <td>Wasabi</td>
            <td>⚠️ Not tested recently</td>
        </tr>
        <tr>
            <td>Backblaze B2</td>
            <td>⚠️ Not tested recently</td>
        </tr>
        <tr>
            <td>Hetzner</td>
            <td>⚠️ Not tested recently</td>
        </tr>
        <tr>
            <td>Vultr</td>
            <td>⚠️ Not tested recently</td>
        </tr>
        <tr>
            <td>MinIO (S3)</td>
            <td>⚠️ Not tested recently</td>
        </tr>
        <tr>
            <td>MinIO (native)</td>
            <td>❌ Never tested</td>
        </tr>
        <tr>
            <td>Alibaba OSS</td>
            <td>❌ Never tested</td>
        </tr>
        <tr>
            <td>MongoDB GridFS</td>
            <td>✔️ Extremely well tested (95% test cases passing)</td>
        </tr>
        <tr>
            <td>Git</td>
            <td>✔️ Extremely well tested (95% test cases passing)</td>
        </tr>
    </tbody>
</table>