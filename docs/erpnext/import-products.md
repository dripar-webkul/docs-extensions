# UnoPim - Import Products from ERPNext

Imports ERPNext **Items** into UnoPim as products. Run [Import Attributes](./import-attributes.md) and [Import Categories](./import-categories.md) first so the products' references already exist.

The job type is listed as **ERPNext: Item → Products**.

**Prerequisite:** set up your [credentials](./setup-credentials.md) first.

## Steps

1. Go to **Data Transfer → Imports** and click **Create Import**.
2. Enter a unique **Code** and select **ERPNext: Item → Products** as the type.
3. Set the filters below, then click **Save changes**.
4. Click **Import Now** to run the job.

![Create Import](./assets/import/Create-Import-product.png)

## Filters

| Setting | What it does |
| --- | --- |
| **Credential** | Select which ERPNext site to import from. *(required)* |
| **Channel** | The UnoPim channel imported product data is assigned to. Defaults to the default channel. |
| **Locale** | The language / locale imported product data is stored under. Defaults to the default channel's default locale. |
| **Currency** | The currency imported prices are stored under. Defaults to the base currency. |


## Track the Job

Follow progress in **Data Transfer → Job Tracker**, which shows the created / updated counts and a downloadable log.

![Job Tracker](./assets/import/Job-Tracker-product-import.png)

## Re-running an Import

You can re-run a product import at any time. Sync mappings keep each product's identity across runs, so re-syncs **update** existing UnoPim products instead of creating duplicates. Items whose ERPNext `modified` timestamp has not changed since the last import are skipped. Changed Items overwrite the imported values in UnoPim, even if the product was edited in UnoPim in the meantime.
