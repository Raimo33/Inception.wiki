# Logging Standards

## Overview

This document outlines the logging standards and configuration rules for all services in our Docker environment. We have adopted file-based logging to ensure consistency across all containers. This approach is necessary as some services, such as `vsftpd`, do not support logging to `stdout`/`stderr`, but all services support writing to files.

## Logging Standard

All services must adhere to the following logging standard:

1. **Log Files Location:**
   - Logs must be written to files located in the `/var/log/<service_name>/` directory.
   - The log files should follow the format `/var/log/<service_name>/**/*.log`.

2. **Docker Volumes Management:**
   - Each service must mount its `/var/log` directory to a Docker volume named `<service_name>_logs`.
   - Example volume configuration:
     ```yaml
     volumes:
       - <service_name>_logs:/var/log/<service_name>
     ```

3. **Fluentd Centralization:**
   - The Fluentd container must be configured to bind to all log volumes.
   - For each service, Fluentd should:
     1. **Parse Logs:** Identify logs by tag and parse them based on the log path, timestamp, and content.
     2. **Output Logs to `stdout`:** Send the parsed logs to `stdout` for real-time monitoring.
     3. **Output Logs to Permanent Volume:** Save the logs to a designated permanent volume, `LOGS_DIR`, for long-term storage and retrieval.

## Example Configuration

### **Docker Compose Configuration:**

```yaml
services:
  vsftpd:
    volumes:
      - vsftpd_logs:/var/log/vsftpd

  mariadb:
    volumes:
      - mariadb_logs:/var/log/mariadb

  fluentd:
    volumes:
      - vsftpd_logs:/var/log/vsftpd
      - mariadb_logs:/var/log/mariadb
    # Fluentd configuration will parse logs from these directories and handle them accordingly.

volumes:
  vsftpd_logs:
  mariadb_logs:

