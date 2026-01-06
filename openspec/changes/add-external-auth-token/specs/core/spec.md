# Spec: External Auth Token

## MODIFIED Requirements

### Requirement: Manifest Generation
The system SHALL generate a Stremio-compatible manifest.json.

#### Scenario: Basic Manifest
- **WHEN** a request is made to `/manifest.json`
- **THEN** a JSON response with addon metadata is returned

#### Scenario: Manifest with External Auth Token
- **GIVEN** `EXTERNAL_AUTH_TOKEN` is set to `my-token`
- **WHEN** a request is made to `/manifest.json`
- **THEN** the `icon` URL includes `?token=my-token`

### Requirement: Stream Resolution
The system SHALL resolve streams for movies and series.

#### Scenario: Get Streams
- **WHEN** a request is made to `/:userConfig/stream/:type/:id.json`
- **THEN** a list of streams is returned

#### Scenario: Stream URLs with External Auth Token
- **GIVEN** `EXTERNAL_AUTH_TOKEN` is set to `my-token`
- **WHEN** a request is made to `/:userConfig/stream/:type/:id.json`
- **THEN** all stream `url` fields include `?token=my-token`
