<div align="center">

```mermaid
---
config:
  sankey:
    width: 1000
    height: 560
    useMaxWidth: true
    showValues: true
    prefix: ""
    suffix: " hours"
    linkColor: gradient
    nodeAlignment: justify
    nodeWidth: 18
    nodePadding: 16
---
sankey-beta

Purple Team Program,Planning and Governance,15
Purple Team Program,Threat Intelligence,15
Purple Team Program,Telemetry Engineering,20
Purple Team Program,Detection Validation,25
Purple Team Program,Incident Response,15
Purple Team Program,Metrics and Reporting,10

Planning and Governance,Authorization and Scope,6
Planning and Governance,Rules of Engagement,5
Planning and Governance,Safety and Rollback,4

Threat Intelligence,Adversary Profiles,5
Threat Intelligence,ATT&CK Mapping,6
Threat Intelligence,Scenario Prioritization,4

Telemetry Engineering,Endpoint Telemetry,7
Telemetry Engineering,Identity Telemetry,5
Telemetry Engineering,Network Telemetry,5
Telemetry Engineering,Cloud Telemetry,3

Detection Validation,Atomic Tests,9
Detection Validation,Detection Engineering,8
Detection Validation,Retesting,5
Detection Validation,Adversary Emulation,3

Incident Response,Alert Triage,5
Incident Response,Investigation,4
Incident Response,Containment,3
Incident Response,Recovery,3

Metrics and Reporting,Coverage Assessment,4
Metrics and Reporting,Response Metrics,3
Metrics and Reporting,Remediation Tracking,3
```

# **`Awesome`** [Purple](https://www.checkpoint.com/cyber-hub/cyber-security/what-is-a-purple-team/) Teaming [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
</div>

[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://youtube.com/playlist?list=PL9V4Zu3RroiXKnIUOQvA0beVe_8axA-3T&si=gzqsiH6SNct3bhTE) 
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)](https://www.reddit.com/r/purpleteamsec/new/)

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefense"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

```mermaid
ishikawa-beta
  Purple Teaming - 12-Month Roadmap
    Months 1-2: Plan
      Governance and authorization
      Rules of engagement
      Threat intelligence
      ATT&CK coverage

    Months 3-4: Instrument
      Isolated test laboratory
      Endpoint telemetry
      Network and cloud logs
      Detection engineering

    Months 5-6: Validate
      Atomic tests
      Observe and collect evidence
      Tune and retest
      Response playbooks

    Months 7-8: Expand
      Identity scenarios
      Endpoint scenarios
      Network scenarios
      Cloud scenarios

    Months 9-10: Scale
      Adversary emulation
      CALDERA orchestration
      Detection as code
      Automated validation

    Months 11-12: Measure
      Detection coverage
      Response speed
      Regression testing
      Capstone exercise
```

## 📖 Contents
- [My Other Awesome Lists](#my-other-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)

## What is a [Purple](https://www.crowdstrike.com/en-us/cybersecurity-101/advisory-services/purple-teaming) Team?


## Purple Teams vs. [Red Teams](https://github.com/cybersecurity-dev/awesome-red-teaming) vs. [Blue Teams](https://github.com/cybersecurity-dev/awesome-blue-teaming)


## Purple Team: Summary by Phase

| Phase | Objective | Key activities | Recommended tools | Primary output |
|---|---|---|---|---|
| **1. Scope and authorize** | Establish safe and measurable exercise boundaries | Define objectives, authorized systems, test windows, responsibilities, rules of engagement and stop conditions | VECTR, PlexTrac, AttackForge, Jira, Azure DevOps | Approved exercise plan and rules of engagement |
| **2. Model threats** | Identify adversary behaviors relevant to the organization | Review threat intelligence, select attack scenarios and map tactics, techniques and procedures | MITRE ATT&CK, ATT&CK Navigator, Control Validation Compass | Prioritized ATT&CK techniques and threat scenarios |
| **3. Prepare the environment** | Create a controlled environment and confirm visibility | Configure test systems, accounts, logging, time synchronization, SIEM ingestion, backups and recovery procedures | DetectionLab, Splunk Attack Range, GOAD, AutomatedLab, CloudGoat, Kubernetes Goat | Test environment with verified telemetry |
| **4. Run atomic tests** | Validate one technique or security control at a time | Execute small, controlled tests and verify prevention, telemetry and alert generation | Atomic Red Team, Invoke-AtomicRedTeam, PurpleSharp, Stratus Red Team | Pass or fail result for each tested technique |
| **5. Emulate adversaries** | Test defenses against realistic, multi-step attack chains | Execute scenarios involving discovery, execution, persistence, privilege escalation and lateral movement | Apache CALDERA, SCYTHE, Prelude Operator, Infection Monkey, MITRE emulation plans | End-to-end attack narrative and control-validation results |
| **6. Collect telemetry** | Verify the availability of endpoint, network, identity and cloud data | Collect process events, authentication records, network activity, packets and cloud audit logs | Sysmon, Velociraptor, Zeek, Suricata, Security Onion, Wazuh, Arkime | Searchable evidence and telemetry-coverage map |
| **7. Validate detections** | Determine whether simulated behaviors are detected correctly | Run detection queries, review alerts and investigate false positives and false negatives | Sigma, YARA, Chainsaw, Hayabusa, Zircolite, KQL, SPL, Elastic Detection Rules | Validated analytics and documented detection gaps |
| **8. Validate response** | Test analyst workflows and automated response capabilities | Triage alerts, enrich evidence, create cases, isolate systems and execute response playbooks | TheHive, Cortex, Shuffle, Microsoft Sentinel, Microsoft Defender XDR, SOAR platforms | Incident timeline and response-performance results |
| **9. Analyze attack paths** | Identify routes that could enable broader compromise | Analyze identity relationships, excessive privileges, exposed services and cloud permissions | BloodHound, AzureHound, Adalanche, PingCastle, Purple Knight, CloudFox, Cartography | Prioritized identity and infrastructure attack paths |
| **10. Measure and report** | Convert technical results into actionable measurements | Record prevention, visibility, detection and response outcomes; assign remediation owners | VECTR, ATT&CK Navigator, DefectDojo, PlexTrac, Grafana | Coverage dashboard, findings report and remediation backlog |
| **11. Remediate and tune** | Close identified security gaps | Improve logging, change configurations, create detections, adjust controls and refine response playbooks | Sigma, SIEM and EDR platforms, configuration-management tools, Jira, Azure DevOps | Updated controls, detections and response procedures |
| **12. Retest continuously** | Verify remediation and prevent security regressions | Repeat failed tests, schedule recurring validation and monitor coverage over time | Atomic Red Team, Apache CALDERA, VECTR, BAS platforms, CI/CD pipelines | Verified remediation and security-maturity trends |

## Purple Team Tools

### Scope and authorize
### Model threats
### Prepare the environment
### Run atomic tests
### Emulate adversaries
### Collect telemetry
### Validate detections
### Validate response
### Analyze attack paths
### Measure and report
### Remediate and tune
### Retest continuously
### `AI-powered Purple Team Assistant` Tools

##

### My Other Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/awesome-purple-teaming/graphs/contributors)!

### License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

[🔼 Back to top](#awesome-purple-teaming-)
