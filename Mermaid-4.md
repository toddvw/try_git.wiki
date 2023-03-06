"Pick a system you know you need to build for your project"


``` mermaid

flowchart TD

  User["Accountant\n[Person]\n\nEnd user of Investran"]

  AM["Accounting Module\n[Software System]\n\nWindows desktop app for\naccounting entries"]
  RW["Report Wizard\n[Software System]\n\nWindows desktop app for\nreport generation"]
  CRM["Investran Web Site\n[Software System]\n\nWeb site providing services\nincluding CRM, DIU, etc."]

  User -- Opens and runs --> AM
  User -- Opens and runs --> RW
  User -- Browses to --> CRM


```


``` mermaid
---
title: Investran System Diagram
---
flowchart TD

  User(("Accountant\n[Person]\n\nEnd User"))

  AM["Accounting Module\n[Software System]\n\nWindows desktop app for\naccounting entries"]
  RW["Report Wizard\n[Software System]\n\nWindows desktop app for\nreport generation"]
  CRM["Investran Web Site\n[Software System]\n\nWeb site providing services\nincluding CRM, DIU, etc."]

  subgraph FW-INV7WEB-1
  WS[("Investran\nWeb Server\n\n[Software System]")]
  end

  subgraph SQLCLUSTER
  DB[("Investran\nMain Database\n\n[SQL DB]")]
  DBS[("Investran\nStage Database\n\n[SQL DB]")]
  end

  subgraph FW-INV7APP-1
  PS["Investran\nProcess Service\n\n[Software System]"]
  end

  User -- Opens and runs --> AM
  User -- Opens and runs --> RW
  User -- Browses to --> CRM

  AM <-- Acct Data --> DB
  AM -- "AT jobs" --- PS
  DB -- Reports --> RW

  CRM --- WS
  PS -- Data --- DBS
  WS -- DIU jobs --- PS

```