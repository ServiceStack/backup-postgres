# Configuration Examples

This directory contains example configurations for different deployment scenarios.

## Files

- **`kamal-accessory.yml`** - Kamal accessory configurations for various scenarios
- **`docker-compose-scenarios.yml`** - Docker Compose examples for different use cases
- **`.env.example`** - Environment variable examples with explanations

## Scenarios Covered

### Kamal Accessory Examples

1. **Basic Local Backup** - Simple setup with local backup storage only
2. **AWS S3 Integration** - Backup to AWS S3 with retention policies
3. **Cloudflare R2 Integration** - Using Cloudflare R2 as backup storage
4. **High-Frequency Backups** - Hourly backups for critical applications

### Docker Compose Examples

1. **Basic Local Setup** - Simple PostgreSQL with local backups
2. **S3 Integration** - Using environment files for AWS credentials
3. **Multi-Database Setup** - Backing up multiple PostgreSQL instances
4. **Development Setup** - Frequent backups for development environments

## Usage

### For Kamal

1. Copy the relevant section from `kamal-accessory.yml` to your `config/deploy.yml`
2. Create a `.env` file based on `.env.example`
3. Set your secrets using Kamal's secret management

### For Docker Compose

1. Copy the relevant configuration from `docker-compose-scenarios.yml`
2. Create a `.env` file based on `.env.example`
3. Run with `docker compose up -d`

## Customization

### Backup Frequency

- **Hourly**: `BACKUP_INTERVAL=3600`
- **Every 6 hours**: `BACKUP_INTERVAL=21600`
- **Every 12 hours**: `BACKUP_INTERVAL=43200`
- **Daily**: `BACKUP_INTERVAL=86400` (default)

### Retention Policies

- **Local retention**: Set `RETENTION_DAYS` (default: 7)
- **Cloud retention**: Set `S3_RETENTION_DAYS` (optional)

### Storage Options

- **Local only**: Don't set S3 variables
- **AWS S3**: Set `S3_BUCKET`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`
- **Cloudflare R2**: Same as S3 plus `AWS_ENDPOINT_URL`

## Security Notes

- Always use environment files or secret management for credentials
- Never commit credentials to version control
- Use IAM roles with minimal required permissions for S3/R2 access
- Consider using read-only database users for backups when possible
