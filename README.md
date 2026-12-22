## Мережева топологія
```mermaid

flowchart TB
    subgraph LAB["Isolated Virtual Lab — 192.168.56.0/24"]
        KALI["Kali Linux<br/>192.168.56.108"]
        LINUX["Metasploitable 3 Linux<br/>192.168.56.121"]
        WINDOWS["Metasploitable 3 Windows<br/>192.168.56.122"]

        KALI <-->|Host-Only Network| LINUX
        KALI <-->|Host-Only Network| WINDOWS
        LINUX <-->|Host-Only Network| WINDOWS
    end

    style LAB fill:#e8f1fa,stroke:#3478b8,stroke-width:2px

```