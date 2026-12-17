# UnoPim - Export Products to ERPNext

Exports UnoPim products (simple and variant, with attributes, images and pricing) to ERPNext as **Items**.

The job type is listed as **ERPNext: Products → Item**.

**Prerequisites:** set up your [credentials](./setup-credentials.md), configure [Attribute Mapping](./attribute-mapping.md), and (recommended) run [Export Attributes](./export-attributes.md) and [Export Categories](./export-categories.md) first.

The job fails if no attribute mapping has been saved.

## Steps

1. Go to **Data Transfer → Exports** and click **Create Export**.
2. Enter a unique **Code** and select **ERPNext: Products → Item** as the type.
3. Set the filters below, then click **Save changes**.
4. Click **Export** to run the job.

![Create Export](./assets/exports/Create-Export-product-1.png)

## Filters

**Data to export**

| Filter | Purpose |
| --- | --- |
| **Channels** / **Locales** | Channel and locale the product data is taken from. *(required)* |
| **Currencies** | Currency used for exported prices. *(required)* |
| **Attributes** | Limit the export to selected attributes. |

**Output**

| Option | Purpose |
| --- | --- |
| **Credential** | ERPNext site to export to. *(required)* |
| **With Media** | Also export product images. |
| **Date Format** | Format used for date values. |

**Data filters** - narrow down which products are exported:

| Filter | Purpose |
| --- | --- |
| **Attribute Families** | Export only products of the chosen families. |
| **Status** | Enabled / disabled products. |
| **Completeness** | Filter by completeness condition. |
| **Time Condition** | Filter by a date condition (e.g. recently updated). |
| **Categories** | Tick the categories to export. |
| **Identifiers** | Enter comma-separated SKUs (for example, `SKU-1,SKU-2`) to export specific products. Leave blank to export the full catalog. |

![Data filters](./assets/exports/Create-Export-product-2.png)

The job ignores unknown SKUs and logs how many SKUs were entered and how many matched.

**Attribute Conditions** - add rules on attribute values, e.g. `price` *Greater than* `10`. Use **Add another attribute condition** for more rules.

![Attribute conditions](./assets/exports/Edit-Export-product-3.png)

## Exporting Products with Variations

Many products in UnoPim aren't single items - they come in variations such as **size**, **color**, or **material**. The **ERPNext: Products → Item** job handles these automatically:

- The parent product is exported as an ERPNext **Item template** (with **Has Variants** enabled).
- Each variation is exported as a **variant Item** linked to that template.

Make sure the relevant variant attributes have been exported first (see [Export Attributes](./export-attributes.md)), so ERPNext can build the variants correctly.

## Re-running an Export

You can re-run a product export at any time to push the latest changes. Sync mappings keep each product's identity across runs, so re-syncs **update** existing ERPNext Items instead of creating duplicates. Products that have not changed in UnoPim since the last sync, and whose mapped data is the same, are skipped. Changed products overwrite the mapped fields on the ERPNext Item, even if the Item was edited in ERPNext in the meantime.

## Track the Job

Follow progress in **Data Transfer → Job Tracker**.

![Job Tracker](./assets/exports/Job-Tracker-product-export.png)
