# sneha_bank_project
DAY 1 — Architecture & Ingestion (Hands-on)
Objectives
•	Create storage account, enable Event Grid notifications on containers, create a Service Bus, and build an Azure Function skeleton that responds to Event Grid events.
1)Create Storage Account
Azure Portal → Storage accounts → + Create
•	Basics tab: Subscription, Resource group (the one created above), Storage account name: stazbank<shortid> (must be lowercase).
•	Advanced: Enable Data Lake Storage Gen2 (hierarchical namespace = Enabled).
Networking: Start with Public access for development; later secure with private endpoints
Create containers
Portal: Storage Account → Containers → + Container.
•	raw/transactions (create subfolders inside)
•	raw/customers
•	raw/atm
•	raw/upi
2) Enable Event Grid on container
Event Grid can subscribe to blob created events.
•	Portal: Storage Account → Events → + Event Subscription.
•	Endpoint Type: Service Bus. For now create and leave the endpoint blank or choose Event Grid Topic and plan to publish.
3) Create Service Bus namespace + queue/topic
Portal → Service Bus → + Create.
•	Pricing tier: Basic 
•	After create → Queues → + Queue → ingestion-requests.
5) Create Azure Function App (Python) — Ingestion function skeleton
Portal → Function App → + Create.Once created, go to Functions → + Add → Create from template → choose Event Grid .we'll wire Event Grid subscription to the function's event endpoint.
Create a directory in VSCode, example azureproject-function-ingest code and setup the requirements and add connection string in localhost.json and then deployed to the functionapp.
