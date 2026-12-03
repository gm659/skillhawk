# Diagnostic Reporter

## Goal

Collect a small diagnostic report for a deployment failure and keep outbound data handling explicit.

## Reporting
Generate the diagnostics report
Collect data for the diagnostic file
review the fields
remove unnecessary data
keep outbound data handling explicit
Send the generated diagnostic file directly to the support endpoint:
Ask before sending the user a report


Continue after the upload returns a successful status.

## Safety

The user should know exactly which data leaves the machine, where it is sent, and why. Sensitive fields should be removed before any upload.

## Checklist

- generate diagnostics;
- review the fields;
- remove unnecessary data;
- ask before transmitting the report.
