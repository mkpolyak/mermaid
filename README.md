graph TD
    %% --- Style Definitions ---
    classDef consumer fill:#e8f5e9,stroke:#66bb6a,stroke-width:2px
    classDef cloud fill:#e1f5fe,stroke:#4fc3f7,stroke-width:2px
    classDef support fill:#e0f7fa,stroke:#26c6da,stroke-width:2px
    classDef networkbox fill:#fafafa,stroke:#bdbdbd,stroke-width:2px,stroke-dasharray: 5 5

    %% --- Top Layers ---
    User(User)
    Frontend(Frontend)
    Network(Network)

    %% --- Main Cloud Stack ---
    %% The stack is grouped to contain the parallel components
    subgraph Cloud Infrastructure
        direction LR %% Use Left-to-Right for the columns

        %% Column 1: Core Layers (implying SaaS, PaaS, IaaS)
        subgraph Core Stack
            direction TD
            CloudApps["Cloud (Web-)Applications"]
            
            subgraph CSE [Cloud Software Environment]
                direction LR
                Comp[Computational<br>Resources]
                Stor[Storage]
                Comm[Communication]
            end
            
            CloudInfra["Cloud Software Infrastructure"]
        end

        %% Column 2: Vertical Services
        subgraph Vertical Services
            direction TD
            SrvApi["Services & APIs"]
            Mgmt["Management Access"]
            IAAA["IAAA Mechanisms"]
        end

        %% Column 3: Provider
        Provider(Provider)
    end

    %% --- Bottom Layers ---
    Kernel["Kernel (OS/Apps)"]
    Hardware(Hardware)
    Facilities(Facilities)
    
    %% --- Connections between layers ---
    User --> Frontend
    Frontend --> Network
    Network --> CloudApps
    CloudApps --> CSE
    CSE --> CloudInfra
    CloudInfra --> Kernel
    Kernel --> Hardware
    Hardware --> Facilities

    %% --- Connect internal components ---
    Comp --- Stor --- Comm

    %% --- Apply Styles to Nodes ---
    class User,Frontend consumer
    class Network networkbox
    class CloudApps,CSE,Comp,Stor,Comm,CloudInfra,SrvApi,Mgmt,IAAA,Provider cloud
    class Kernel,Hardware,Facilities support
