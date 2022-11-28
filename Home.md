The Best Bets loader is responsible for retrieving documents from the [bestbets-content](https://github.com/nciocpl/bestbets-content) repository and storing it in Elasticsearch for use by the [Best Bets API](https://github.com/nciocpl/bestbets-api)

## High-level data flow

```mermaid
flowchart LR

   Content[bestbets-content repo] --> Loader[Best Bets Loader] --> Elasticsearch --> API[Best Bets API] --> App[Sitewide Search React App]

```