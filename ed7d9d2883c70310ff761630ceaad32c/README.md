# Weekend – ServiceNow Application

This repository contains the source-controlled files for the Weekend ServiceNow application.

## Overview
- The application is maintained in ServiceNow and synchronized with GitHub.
- The repository stores application metadata and configuration records.
- ServiceNow XML files represent application and platform records.
- The `update/` directory contains exported update records.
- `sn_source_control.properties` stores ServiceNow source-control configuration.
- `checksum.txt` contains checksum information for the exported snapshot.

## Repository structure
- `sys_app_*.xml` describes the ServiceNow application.
- `update/sys_user_role_*.xml` contains user role records.
- `update/sys_embedded_help_role_*.xml` contains embedded help role records.
- `README.md` provides project documentation.

## Development
1. Make application changes in the appropriate ServiceNow instance.
2. Review the changes before committing them to source control.
3. Keep generated ServiceNow files together as a consistent snapshot.
4. Use a feature branch for experiments and isolated changes.
5. Test changes in a non-production environment before deployment.
6. Review the Git diff to ensure only intended files are included.
7. Use meaningful commit messages that explain each change.

## Important
- Avoid manually editing generated XML unless you understand the impact.
- Do not commit credentials, secrets, or personal data.
- Follow your team's review and deployment process before merging changes.
