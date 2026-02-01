
# MS Graph Devices Data Pipeline

This project provides a Databricks notebook (`nb-msgraph-devices-0.ipynb`) to automate the daily extraction of device data from Microsoft Graph API and store it in an Azure Data Lake. The solution is designed for InfoSec and IT teams to centralize device inventory and status for analytics and compliance.


# Getting Started

## Prerequisites
- Azure Databricks workspace
- Access to Azure Data Lake
- Required secrets in Azure Key Vault (client ID, client secret, etc.)
- Python 3.x

## Installation
1. Clone this repository.
2. Install Python dependencies:
	 ```bash
	 pip install -r Notebooks/requirements.txt
	 ```
3. Upload the notebook to your Databricks workspace or run locally in VS Code with Databricks Connect.

## Configuration
- Set up Databricks secrets for:
	- `App-MSgraph-API-client-id`
	- `App-MSgraph-API-client-id-secret`
- Configure the following parameters in the notebook or Databricks widgets:
	- `scope_name` (Key Vault scope)
	- `storageaccount` (Data Lake storage account)


# Usage

1. Install dependencies as above.
2. Open the notebook `Notebooks/nb-msgraph-devices-0.ipynb` in Databricks or VS Code.
3. Set the required parameters (scope, storage account, etc.).
4. Run all cells to:
	- Authenticate to Microsoft Graph
	- Retrieve device data
	- Store the data as CSV in the Data Lake, partitioned by date

The notebook uses helper modules (`accessTokenFunc`, `dateFunc`, `lakeFunc`) for authentication, date formatting, and Data Lake operations. Ensure these are available in your Databricks environment or adjust imports as needed.


# Contributing

Contributions are welcome! Please open issues or submit pull requests for improvements, bug fixes, or new features.

