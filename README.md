# fcp-fdm-performance-test-suite

A JMeter based performance test suite for the [Farming Operation Data Store (FODS)](https://github.com/DEFRA/fcp-fdm), run on the CDP Platform.

FODS consumes events that FCP services publish to SNS, and stores them so they can be queried. This suite measures:

1. **Ingestion**: how quickly FODS consumes a known volume of events from its queue and stores them
2. **API read performance**: how the FODS API responds under sustained concurrent load

> **Naming:** The Farming Data Model (FDM) has been rebranded as the Farming Operation Data Store (FODS). The repository, CDP service names, hostnames and S3 bucket retain the `fcp-fdm` prefix for backwards compatibility with CDP.

- [Tests](#tests)
- [Code quality checks](#code-quality-checks)
- [Licence](#licence)
  - [About the licence](#about-the-licence)

## Setup

A pre-commit hook stops real-looking CRNs and SBIs being committed. Only use synthetic identifiers: CRNs from 9000000000 to 9999999999 and SBIs from 800000000 to 899999999. Pull requests run the same check.

Run this once per clone to install the hook (requires Node.js 22 or later and npm 11.10 or later):

```bash
npm install
npm run setup:husky
```

See [synthetic ID check](https://github.com/DEFRA/fcp-sfd-core/tree/main/scripts/check-synthetic-ids) for how to allow numbers that aren't identifiers.

## Build

Test suites are built automatically by the [.github/workflows/publish.yml](.github/workflows/publish.yml) action whenever a change are committed to the `main` branch.
A successful build results in a Docker container that is capable of running your tests on the CDP Platform and publishing the results to the CDP Portal.

## Run

The performance test suites are designed to be run from the CDP Portal.
The CDP Platform runs test suites in much the same way it runs any other service, it takes a docker image and runs it as an ECS task, automatically provisioning infrastructure as required.

## Local Testing

The `fcp-fdm-performance-test-suite` can be ran locally via Docker compose.

You will first need to run the service you wish to test against locally.

Once this is complete, you can trigger a local test run:

```bash
./test.sh
```

Test reports are saved locally and can be viewed in `reports` directory.

## Tests

The scenario in [scenarios/test.jmx](scenarios/test.jmx) runs two tests, one after the other.

### 1. Ingestion test (setUp thread group)

[fcp-fdm-event-publisher-stub](https://github.com/DEFRA/fcp-fdm-event-publisher-stub) generates the load by publishing events to SNS, the same route real FCP services use.

```
publisher stub ──▶ SNS ──▶ SQS ──▶ FODS consumer ──▶ MongoDB ──▶ GET /api/v1/{messages,documents,crm,payments}
```

A single thread:

1. **Read baseline**: reads the newest record of each type, then checks again 5 seconds later. If new records are still arriving, the test fails without publishing, because the result would be wrong
2. **Publish events**: splits `INGEST_REPETITIONS` across `INGEST_PUBLISHERS` requests to the stub. The stub responds `202` straight away and publishes in the background, so the requests run in parallel
3. **Wait for records (poll)**: polls each list endpoint until the expected number of new records exists, or `INGEST_TIMEOUT_SECONDS` passes. FODS has no count endpoint, so this requests the page that only exists once enough records do
4. **Count events**: pages through the new records and counts the events in them, repeating until all have arrived
5. **Verify events ingested**: reports the result, for example `Ingested 10120 events in 100.0s (101.2 events/s, 10 publishers)`, or fails with the reason. The message also appears in the JMeter log and the CSV report

The reported rate runs from the first to the last event FODS received, using FODS's own timestamps. The **Ingest events** row in the HTML report is different: it runs from the first publish request until the expected records can be read, so it includes any delay before FODS starts.

When you read the results, keep in mind:

- **The stub can be the limiting factor.** Watch the FODS queue's `ApproximateNumberOfMessagesVisible` metric during the test. A growing backlog means FODS is the limit. If the queue stays near empty, the stub is: raise `INGEST_PUBLISHERS`, or the stub's instance count if its CPU is maxed out
- **An idle consumer starts slowly.** FODS backs off for up to 32 seconds between polls when its queue is empty. This affects the **Ingest events** row but not the reported rate
- **Nothing else should publish events during the test.** Extra events make the count too high, which fails the test
- **The baseline check can miss a queue that FODS isn't consuming.** Check the queue is empty before you start
- **A failed ingestion test doesn't fail the run.** Check the report's error table. After a timeout, FODS may still be ingesting while the read load runs

The test is skipped when `DISABLE_EVENTS=true`.

| Variable                        | Default                                    | Description                                                                                         |
| ------------------------------- | ------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| `DISABLE_EVENTS`                | `false`                                    | Skip the ingestion test                                                                             |
| `INGEST_REPETITIONS`            | `230`                                      | Repetitions of the stub's full set of scenarios. Each publishes 46 events, so the default is 10,580 |
| `INGEST_PUBLISHERS`             | `10`                                       | Number of requests the repetitions are split across                                                 |
| `INGEST_EVENTS_PER_REPETITION`  | `44`                                       | Events stored per repetition. FODS deliberately doesn't store the 2 message validation failures     |
| `INGEST_RECORDS_PER_REPETITION` | `messages:13,documents:3,crm:3,payments:6` | Records created per repetition, by list endpoint                                                    |
| `INGEST_TIMEOUT_SECONDS`        | `600`                                      | How long to wait for ingestion before failing the test                                              |
| `INGEST_POLL_INTERVAL_MS`       | `2000`                                     | How often to poll for records                                                                       |

`INGEST_EVENTS_PER_REPETITION` and `INGEST_RECORDS_PER_REPETITION` must match the stub's scenarios. Update them if scenarios are added to or removed from the stub.

### 2. API read load (main thread group)

This starts once the ingestion test has finished. Each thread repeatedly calls `GET /health` and the messages, documents, CRM and payments list endpoints.

| Variable               | Default | Description                                                                          |
| ---------------------- | ------- | ------------------------------------------------------------------------------------ |
| `API_THREADS`          | `75`    | Concurrent threads calling the API                                                   |
| `API_RAMP_UP_SECONDS`  | `30`    | Time taken to start all the threads                                                  |
| `API_DURATION_SECONDS` | `630`   | How long the read load runs, including the ramp-up                                   |
| `API_READS_PER_SECOND` | `0`     | Target calls per second to **each** endpoint, across all threads. `0` means no limit |

## Authentication

The test suite supports optional Microsoft Entra (Azure AD) authentication using OAuth 2.0 client credentials flow. This allows testing of authenticated APIs without manual token management.

### How It Works

1. **Token Acquisition**: During the Setup Thread Group, a single access token is requested from Microsoft Entra (`login.microsoftonline.com`)
2. **Token Sharing**: The token is extracted and stored in the `${access_token}` variable, shared across all test threads
3. **Authorization Header**: When enabled, each request to the Messages API automatically includes `Authorization: Bearer ${access_token}`

### Configuration

Authentication is controlled via environment variables in the `.env` file:

```env
# Enable/disable authentication
AUTH_ENABLED=true

# Microsoft Entra credentials
TENANT_ID=your-azure-tenant-id
CLIENT_ID=your-app-client-id
CLIENT_SECRET=your-app-secret
```

### Token Lifecycle

- Tokens are acquired **once** during test setup
- The token is shared across all threads
- The token expires after 60 minutes, they remain valid for the complete test run

### Disabling Authentication

To test unauthenticated endpoints or run tests in environments without authentication:

```env
AUTH_ENABLED=false
```

When disabled, the test suite skips token acquisition and does not add Authorization headers to requests.

## Code quality checks

After installing the development dependencies, run `npm run check` locally before opening a pull
request. CI runs the same code quality checks.

## Licence

THIS INFORMATION IS LICENSED UNDER THE CONDITIONS OF THE OPEN GOVERNMENT LICENCE found at:

<http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3>

The following attribution statement MUST be cited in your products and applications when using this information.

> Contains public sector information licensed under the Open Government licence v3

### About the licence

The Open Government Licence (OGL) was developed by the Controller of Her Majesty's Stationery Office (HMSO) to enable
information providers in the public sector to license the use and re-use of their information under a common open
licence.

It is designed to encourage use and re-use of information freely and flexibly, with only a few conditions.
