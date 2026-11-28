# CCSE-102 - Individual Laboratory Evidence Log

**Student name:** Umar Imam Abdullahi  
**Registration number: [REDACTED]
**Linux distribution and version:** Kali Linux Rolling 2026.3  
**Date:** 28 November 2026

## Lab 1 - Governance and access

**Commands executed:**

I initialized the ICDFA offline simulator and created the resource group `rg-icdfa-lab` with the owner tag `Student` and environment tag `training`.

I listed the resource group, assigned the Reader role to the analyst at the resource-group scope, checked the analyst's write permission and attempted a VM creation operation using the analyst account. I also applied and removed a resource group lock and evaluated the simulator's security policies.

**Observed output:**

The resource group was created successfully with the expected tags and local-linux location. The access assignments showed an Owner role for `student-admin` at subscription scope, a Reader role for `auditor` at subscription scope and a Reader role for `analyst` at the `rg-icdfa-lab` resource-group scope.

**RBAC denial test result:**

The analyst's write operation was denied because the assigned Reader role did not provide write permission. The attempted VM creation was also denied. The local audit trail recorded the authorization denial.

**Resource group policy findings:**

I tested the resource group lock and confirmed that it could be removed after the test. I also evaluated the simulator's policies and verified the resource group's final state.

**Screenshots / output file references:**

- E01-01-simulator-initialisation.png
- E01-02-initial-status.png
- E01-03-resource-group-creation.png
- E01-04-resource-group-list.png
- E01-05-reader-role-assignment.png
- E01-06-reader-write-permission-check.png
- E01-07-rbac-denial-event.png
- E01-08-resource-group-lock.png
- E01-09-policy-evaluation.png
- E01-10-resource-group-unlock.png
- E01-11-rbac-assignment-verification.png
- E01-12-resource-group-final-state.png

## Lab 2 - Compute, virtual network and real Linux service

**Simulated VM lifecycle proof:**

I created `vm-demo` in `rg-icdfa-lab` with a simulated Ubuntu operating system and B1s size. I started the VM and listed the VM inventory to confirm that its state was running.

**NSG rule and packet decision proof:**

I created `nsg-demo` with default-deny behaviour. I added an SSH rule allowing TCP port 22 from `192.168.56.0/24`.

The simulator allowed the test from `192.168.56.20` and denied the test from `203.0.113.20`.

I then added a temporary SSH rule allowing access from `0.0.0.0/0`. The policy evaluation identified this as an SSH exposure risk. I removed the wildcard rule and ran the policy evaluation again. The final evaluation returned zero findings.

**Real Linux service health-check output:**

I started the supplied Python health service on port 8088 and used curl to access `http://127.0.0.1:8088/health`. The endpoint returned a healthy response.

**SSH connection or local-only alternative:**

I used the local-only alternative instead of a second computer or SSH tunnel. The `ss` command confirmed that the service was listening on `127.0.0.1:8088`.

**Security observations:**

The NSG tests demonstrated the difference between an allowed and denied simulated network decision. The temporary wildcard SSH rule demonstrated the risk of allowing SSH from every IPv4 source. Removing it resulted in a clean policy evaluation.

The health service was bound to the loopback address and was not exposed as a public service.

**Screenshots / output file references:**

- E02-01-vm-creation.png
- E02-02-vm-startup.png
- E02-03-vm-inventory.png
- E02-04b-private-ssh-rule.png
- E02-04-nsg-creation.png
- E02-05-ssh-allowed-test.png
- E02-06-ssh-denied-test.png
- E02-07-wildcard-ssh-rule.png
- E02-08-policy-warning.png
- E02-09-wildcard-rule-removal.png
- E02-10-policy-final.png
- E02-11-linux-health-service.png
- E02-12-curl-health-check.png
- E02-13-localhost-listening-port.png

## Lab 3 - Storage, integrity and recovery

**Uploaded file SHA-256:**

`c067bc4c4808c9543f5c295cd5b41364b2705f7e2c6039394230589a1cf934f3`

**Verification before restore:**

I uploaded `operations_data.txt` to the simulated storage account `sticdfalab`. The expected and actual SHA-256 values matched, and the verification returned `integrity_ok: true`.

**Backup label:**

`known-good`

**Backup checksum:**

`e38099079231575f4432de2047ed8dc1787ba05ab0c2987859ae311b6c741b0e`

**State change before restore:**

I stopped the simulated VM `vm-demo` before restoring the backup.

**Restore outcome:**

The backup restoration returned `verified: true`. I listed the VM inventory after restoration and confirmed that `vm-demo` returned to the running state.

**Scope / recovery limitations:**

The backup operation restored the simulator's JSON resource inventory only. It did not restore actual VM disks, uploaded blob contents or local files. Therefore, this test demonstrated inventory recovery rather than a complete cloud data recovery process.

**Screenshots / output file references:**

- E03-01-storage-creation.png
- E03-02-insecure-storage-settings.png
- E03-03-policy-security-warning.png
- E03-04-storage-hardening.png
- E03-05-policy-clean-result.png
- E03-06-blob-upload.png
- E03-07-blob-integrity-verification.png
- E03-08-backup-creation.png
- E03-09-vm-stopped-before-restore.png
- E03-10-backup-restoration.png
- E03-11-vm-state-after-restore.png

## Lab 4 - Monitoring and incident operations

**Alert threshold and evaluated alerts:**

I configured the `high-cpu` monitoring rule with an 85% threshold. The simulator generated four synthetic CPU samples. The readings of 86% and 94% for `vm-demo` exceeded the threshold and generated two alerts.

**Audit trail finding:**

I reviewed 24 local simulator audit events. The events included resource group creation, RBAC assignment, an authorization denial, resource group lock changes, VM operations, network security changes, storage configuration, blob upload, backup operations and monitoring activities.

These were local simulator audit events and not Microsoft Azure Activity Logs.

**Risk register and remediation:**

I created a five-entry risk register in `risk_register.csv`. It covers:

1. SSH exposure from a wildcard source.
2. Public storage access and disabled HTTPS enforcement.
3. High simulated CPU readings.
4. Broad administrative privileges.
5. Limitations of inventory-only backup and recovery.

The network and storage weaknesses were remediated in the simulator. The other risks include recommendations for further operational controls.

**Final integrity-checked report:**

I generated `cloud_operations_report.json` using the simulator's report command.

The SHA-256 checksum was verified successfully:

`ee37c6ee56983b571ed5747dcd14ec4b7f404f2cd16acc0127ca12be12053c4d`

The generated report records the simulated resource inventory and configuration. It does not represent a report from a real Azure subscription.

**Screenshots / output file references:**

- E04-01-cpu-monitoring-rule.png
- E04-02-monitoring-samples.png
- E04-03-cpu-alerts.png
- E04-04a-audit-trail.png
- E04-04b-audit-trail.png
- E04-04c-audit-trail.png
- E04-04d-audit-trail.png
- E04-05-final-policy-evaluation.png
- E04-06-operations-report-generation.png
- E04-07-operations-report-checksum.png

## Academic integrity

I performed the practical exercises using the ICDFA offline simulator and my local Kali Linux environment. I did not use a real Microsoft Azure subscription or deploy actual Azure resources.

**AI assistance disclosure:**

I used ChatGPT as an AI learning assistant for step-by-step technical guidance, command explanations, interpretation of simulator outputs, evidence organization and report preparation. I executed the practical commands and reviewed the resulting outputs myself.
