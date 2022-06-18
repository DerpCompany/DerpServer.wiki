Test



```mermaid
flowchart TD   
    BROWSER[Browser]<-- Html Page -->HTML
    APP[Application]<--Response -->API
    subgraph Spring Application

        subgraph Database Layer
            MONGO{MongoDB}
        end

        subgraph Repository Layer
            REPO{Repository}<-- Entity -->MONGO
        end

        subgraph Service Layer
            SERVICE{Service}<-- Domain -->REPO
        end

        subgraph Controller Layer
            HTML{HTML\nController}<-- UseCase -->SERVICE
            API{API\nController}<-- UseCase -->SERVICE
        end
    end
```