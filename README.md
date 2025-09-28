# MuniStream Example Workflows

This repository contains example workflows for the MuniStream platform, demonstrating various operators and patterns for building government service automation workflows.

## Workflows Included

### 1. Document Upload Workflow
- **ID**: `document_upload_workflow`
- **Description**: Demonstrates citizen document upload with S3 storage
- **Features**:
  - File collection from citizens
  - S3 upload with metadata
  - Document validation
  - Admin approval process
  - Document record creation

### 2. Simple Certificate Workflow
- **ID**: `simple_certificate_workflow`
- **Description**: Basic workflow for certificate generation
- **Features**:
  - User data collection
  - Data validation
  - External verification
  - Certificate generation

### 3. Parallel Validation Workflow
- **ID**: `parallel_validation_workflow`
- **Description**: Demonstrates parallel task execution
- **Features**:
  - Parallel validations
  - External API calls
  - Convergence to single approval

## Installation

This plugin is automatically loaded by MuniStream through the plugin system. To use these workflows:

1. Clone this repository to your plugins directory
2. Add to your `plugins.yaml` configuration
3. Restart the MuniStream backend

## Requirements

- MuniStream platform v0.1.0+
- AWS S3 credentials (for document upload workflow)
- Python 3.11+

## Configuration

### AWS S3 (for Document Upload Workflow)

Set the following environment variables in your MuniStream backend:

```bash
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_DEFAULT_REGION=us-east-1
S3_BUCKET_NAME=your-bucket-name
```

## Development

To add new example workflows:

1. Create a new Python file in the `workflows/` directory
2. Define your workflow using the MuniStream DAG API
3. Add the workflow to `plugin.yaml`
4. Submit a pull request

## License

MIT