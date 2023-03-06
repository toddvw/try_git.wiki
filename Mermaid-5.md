``` mermaid

flowchart TD

User["Premium Member\n[Person]\n\nA user of the website who has\npurchased a subscription"]
WA["Web Application\n[.NET Core MVC Application]\n\nAllows members to view and review titles\nfrom a web browser. Also exposes\nan API for the mobile app."]
MA["Mobile Application\n[Xamarin Application]\n\nAllows members to vie and review\ntitles from their mobile devices"]

User -- "Views titles, searches titles\nand reviews titles using\n[HTTPS]" --> WA
User -- "Views titles, searches titles \n and reviews titles using \n [HTTPS]" --> MA

classDef container fill:#1168bd,stroke:#0b4884,color:#fff
classDef person fill:#08427b,stroke:#052e56,color:#fff

class User person
class WA,MA container

```

``` mermaid

flowchart TD

User["Premium Member\n[Person]\n\nA user of the website who has\npurchased a subscription"]
WA["Web Application\n[.NET Core MVC Application]\n\nAllows members to view and review titles\nfrom a web browser. Also exposes\nan API for the mobile app."]
MA["Mobile Application\n[Xamarin Application]\n\nAllows members to vie and review\ntitles from their mobile devices"]
R[("In-Memory Cache \n [Redis] \n\n Titles and their reviews \n are cached")]

User -- "Views titles, searches titles\nand reviews titles using\n[HTTPS]" --> WA
User -- "Views titles, searches titles \n and reviews titles using \n [HTTPS]" --> MA

subgraph listing-service [Listing Service]
  MA -- "Makes API calls to\n[HTTPS]" --> WA
  WA -- "Reads and writed to \n[Redis Serialization Protocol]" --> R
end

classDef container fill:#1168bd,stroke:#0b4884,color:#fff
classDef person fill:#08427b,stroke:#052e56,color:#fff

class User person
class WA,MA,R container

style listing-service fill:none,stroke:#ccc,stroke-width:2px
style listing-service color:#fff,stroke-dasharray: 5 5

```

``` mermaid

---
title: "Listing Service C4 Model: Container Diagram"
---
flowchart TD

User["Premium Member\n[Person]\n\nA user of the website who has\npurchased a subscription"]
WA["Web Application\n[.NET Core MVC Application]\n\nAllows members to view and review titles\nfrom a web browser. Also exposes\nan API for the mobile app."]
MA["Mobile Application\n[Xamarin Application]\n\nAllows members to vie and review\ntitles from their mobile devices"]
R[("In-Memory Cache \n [Redis] \n\n Titles and their reviews \n are cached")]
K["Message Broker\n[Kafka]\n\nImportant domain events\nare published to Kafka"]
TS["Title Service\n[Software System]\n\nProvides an API to retrieve\ntitle information"]
RS["Reviews Service\n[Software System]\n\nProvides an API to retrieve\n and submit reviews"]
SS["Search Service\n[Software System]\n\nProvides an API to search\n for titles"]

User -- "Views titles, searches titles\nand reviews titles using\n[HTTPS]" --> WA
User -- "Views titles, searches titles \n and reviews titles using \n [HTTPS]" --> MA

subgraph listing-service [Listing Service]
  MA -- "Makes API calls to\n[HTTPS]" --> WA
  WA -- "Reads and writed to \n[Redis Serialization Protocol]" --> R
end

WA -. "Publishes messages to\n[Binary over TCP]" ..-> K
WA -- "Makes API calls to \n [HTTPS]" ---> TS
WA -- "Makes API calls to \n [HTTPS]" ---> RS
WA -- "Makes API calls to \n [HTTPS]" ---> SS

classDef container fill:#1168bd,stroke:#0b4884,color:#fff
classDef person fill:#08427b,stroke:#052e56,color:#fff
classDef supportingSystem fill:#666,stroke:#0b4884,color:#fff

class User person
class WA,MA,R container
class TS,RS,SS,K supportingSystem

style listing-service fill:none,stroke:#ccc,stroke-width:2px,color:#fff,stroke-dasharray: 5 5

```

