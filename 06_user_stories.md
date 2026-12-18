# User Stories and Acceptance Criteria

## Epic 1: Asset Management

### US-01: Register an Asset
As an IT Manager,
I want to register business systems,
so that I can monitor their security status.

Acceptance Criteria:
- User can add an asset.
- Asset name and identifier are required.
- Duplicate assets are handled.
- Registered assets appear in the asset list.

## Epic 2: Vulnerability Scanning

### US-02: Initiate a Scan
As a System Administrator,
I want to initiate a vulnerability scan,
so that I can identify potential security issues.

Acceptance Criteria:
- User can select a registered asset.
- User can select an available scan type.
- Scan status is displayed.
- Scan results are linked to the asset.

## Epic 3: Risk Assessment

### US-03: View Vulnerability Severity
As an IT Manager,
I want to view vulnerability severity,
so that I can prioritise remediation.

Acceptance Criteria:
- Findings display severity.
- CVSS score is displayed when available.
- Vulnerability identifier is displayed when available.
- Finding details explain the risk.

## Epic 4: Remediation Tracking

### US-04: Update Remediation Status
As a System Administrator,
I want to update vulnerability status,
so that the team can track resolution.

Acceptance Criteria:
- User can update issue status.
- Status changes are recorded.
- Resolved issues remain available in history.
- Users can identify overdue issues.

## Epic 5: Dashboard

### US-05: View Security Overview
As an IT Manager,
I want to see security information in one dashboard,
so that I can understand the organisation's
security posture.

Acceptance Criteria:
- Dashboard displays total findings.
- Findings are grouped by severity.
- Recent scan activity is displayed.
- Critical issues are highlighted.

## Epic 6: Notifications

### US-06: Receive Critical Alerts
As an IT Manager,
I want to receive critical vulnerability alerts,
so that I can investigate urgent issues quickly.

Acceptance Criteria:
- Critical findings trigger configured alerts.
- Alerts contain affected asset information.
- Alert links open the relevant finding.
