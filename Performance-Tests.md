## How to run performance tests?

1. Setup the test project on your machine by following [these steps](/robinrodricks/FluentStorage/wiki/Automated-Tests)
2. Run the `PerformanceTest` set of tests under `FluentStorage.Tests.Integration.Storage` test group for your chosen provider, to see the data roundtrip test. A single file will be created, uploaded, downloaded, and then verified.

## Test results

### Local Disk performance
Windows x64 machine, July 2026, FluentStorage 8.0.13:

<img width="382" height="186" alt="image" src="https://github.com/user-attachments/assets/e909318e-36d9-4927-8633-a13d66de2abb" />

### SFTP performance
Windows x64 machine to Ubuntu SFTP server, July 2026, FluentStorage 8.0.13:

<img width="375" height="183" alt="image" src="https://github.com/user-attachments/assets/ec568740-72cd-40a3-861d-12e21db53107" />

### MongoDB GridFS performance
Windows x64 machine to local Mongo server, July 2026, FluentStorage 8.0.13:

<img width="372" height="181" alt="image" src="https://github.com/user-attachments/assets/dd79ced7-68be-437c-99f3-debc0ca0b0f8" />

