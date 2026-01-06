# Spec: Core Functionality

## Requirements

### Requirement: Manifest Generation
The system SHALL generate a Stremio-compatible manifest.json.

#### Scenario: Basic Manifest
- **WHEN** a request is made to `/manifest.json`
- **THEN** a JSON response with addon metadata is returned

### Requirement: Stream Resolution
The system SHALL resolve streams for movies and series.

#### Scenario: Get Streams
- **WHEN** a request is made to `/:userConfig/stream/:type/:id.json`
- **THEN** a list of streams is returned
