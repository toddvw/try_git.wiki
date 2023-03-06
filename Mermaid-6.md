``` mermaid


flowchart TD

LP["Limited Partners\n(Investors)"]
GPS["'GP Stakes'\n(Secondaries)\nFund"]
GP["General Partner\n(Manager)"]
FUND["\nFund\n\n"]
PC1["Portfolio\nCompany"]
PC2["Portfolio\nCompany"]

FUND -- "Carry Mgmt Fee" --> GP
LP -- "Investment" --> FUND
GPS -- "Investment" --> GP
GP -- "Share of\n Cashflows" --> GPS
GP -- "Investment\nManager" --> FUND
FUND -- "Investment" --> PC1
FUND -- "Investment" --> PC2

classDef container fill:#f00,stroke:#0b4884,color:#fff
classDef partner fill:#1168bd,stroke:#0b4884,color:#fff
classDef vehicle fill:#666,stroke:#0b4884,color:#fff

class PC1,PC2 container
class LP,GP partner
class FUND vehicle

```