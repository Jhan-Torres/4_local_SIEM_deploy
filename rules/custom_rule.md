#Custom rule created in YAML:

logsource:
  product: fim-critical-files
level: high
status: experimental
enabled: true
detection:
  condition: selection
  selection:
    event.dataset: wazuh.fim
    event.action: modified
    file.path:
      - /root/fim_test/prueba.txt
metadata:
  title: Critical file modified - {{file.path}}
  author: Security Team
  description: Detects changes to critical monitored files.
  references:
    - https://attack.mitre.org/techniques/T1565/001/
    documentation: ''
    supports: []
mitre:
  tactic:
    id:
      - TA0040
    name:
      - Impact
  technique:
    id:
      - T1565
    name:
      - Data Manipulation
  subtechnique:
    id:
      - T1565.001
    name:
      - Stored Data Manipulation
