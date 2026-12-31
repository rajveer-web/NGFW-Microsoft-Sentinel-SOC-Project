
flowchart TB
    Internet(("Internet / Public Network"))

    subgraph Azure["Microsoft Azure – Cyber Lab"]
        direction TB

        subgraph External["External Network"]
            WAN["CY-WAN<br/>10.1.0.0/24"]
            LIGHT["CY-LIGHT<br/>10.1.99.0/24"]
        end

        FW["FortiGate NGFW<br/>FW01 / CY-FW01<br/>Port1: 10.1.0.4/24<br/>Port2: 10.1.200.4/24"]

        subgraph DMZ["CY-DMZ – 10.1.200.0/24"]
            WIN["Server 1<br/>10.1.200.5/24"]
            UB["Server 2<br/>10.1.200.6/24"]
            GW["DMZ Gateway<br/>10.1.200.1"]
        end

        BASTION["Azure Bastion<br/>10.1.98.0/24"]

        subgraph SOC["SOC Monitoring"]
            LOG["Ubuntu Log Forwarder"]
            LA["Log Analytics Workspace"]
            SENT["Microsoft Sentinel"]
        end
    end

    Internet --> WAN
    Internet --> LIGHT
    WAN --> FW
    FW --> DMZ

    BASTION --> WIN
    BASTION --> UB

    FW -. "Syslog / CEF" .-> LOG
    LOG --> LA
    LA --> SENT

    classDef external fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef firewall fill:#fee2e2,stroke:#dc2626,color:#991b1b
    classDef server fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef monitoring fill:#ede9fe,stroke:#7c3aed,color:#4c1d95

    class WAN,LIGHT,BASTION external
    class FW firewall
    class WIN,UB,GW server
    class LOG,LA,SENT monitoring
