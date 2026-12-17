# Import Scope

The **Import Scope** tab lets you limit which Magento attribute sets, attributes, and product attribute values UnoPim imports from a store. Open it from **Magento2 > Credentials**, click a credential, and choose **Import Scope**.

![Import Scope tab](./assets/mapping/import-scope.png)

By default, every field is empty and UnoPim imports the entire Magento catalog. Pick entries only when you want to bring in a subset of families or attributes.

## Rules Shown on the Tab

- **Leave empty to import everything**: an empty list places no restriction on that section.
- **Core fields always import**: product values always include the identifier field (`sku`), attributes mapped on the [Attributes](./attribute-mapping) tab (and their UnoPim targets), `name`, `price`, `status`, and `type_id`. During attribute import, a mapped attribute is kept only if it has options.
- **Narrowing never deletes existing data**: changing the scope preserves data already saved in UnoPim.

A summary line at the top shows how many families and distinct attributes currently restrict the import, for example `Import limited to 2 family(ies) and 10 attribute(s)`.

## Scope Sections

### 1. Families

**Families** lists the Magento attribute sets from your connected store.

- The attribute set, group, and mapping jobs process only the selected sets. To restrict which products the product jobs fetch, follow [Import Only Some Families](#import-only-some-families).
- Leave it empty to allow products and families from all Magento attribute sets.

> [!NOTE]
> When you select **Families** with both **Attributes** and **Product attributes** empty, product imports automatically narrow imported attribute values to the attributes belonging to those selected Magento attribute sets.

### 2. Attributes

**Attributes** lists Magento attributes that carry options (`select`, `multiselect`, `swatch`, and `yes/no`).

- Only the selected option attributes are created or updated when you run the [Magento Attribute](./import-attribute) import job.
- Mapped option attributes from the [Attributes](./attribute-mapping) tab are also kept during attribute import.
- Leave it empty to import all eligible attributes (or all attributes of the selected families if **Families** is set).

### 3. Product attributes

**Product attributes** lists Magento attributes (both user-defined and system attributes, excluding internal flags and media/category fields handled elsewhere) whose values can be stored on products.

- Only the values of the selected attributes are written to UnoPim products during [Magento Simple Product](./import-product) and **Magento Model Product** imports.
- Core fields (`sku`, `name`, `price`, `status`, `type_id`), mapped attributes, and configurable variation axis attributes are always included so products and variants remain valid.
- When this list is empty, product imports use **Attributes**. If both lists are empty, **Families** narrows the values. With all three lists empty, every eligible value is imported.

## How Import Scope Affects Import Jobs

| Import Job | Effect of Import Scope |
|---|---|
| **Magento Attribute** | Imports only attributes matching **Attributes** (plus mapped option attributes). |
| **Magento Attribute Set** | Imports only attribute sets selected in **Families**. |
| **Magento Attribute Group** | Imports groups only for attribute sets selected in **Families**. |
| **Magento Product Attribute Mapping** | Maps attributes only for sets in **Families** and attributes allowed by **Attributes**. |
| **Magento Simple Product** | Applies the optional family filter below and saves values only for **Product attributes** (plus always-included fields). |
| **Magento Model Product** | Applies the same family filter to configurable parents and saves values for **Product attributes** (plus always-included fields and variation axes). |

## Import Only Some Families

1. Select **Families** on the credential and click **Save**.
2. Run the [attribute set import](./import-attribute) and verify the selected sets have imported families in UnoPim.
3. Turn on **Import family specific products** in each [product import job](./import-product#product-job-switches). The job fetches products from the selected sets that have imported families.

With the switch off, or if none of the selected sets has an imported family, the job fetches products across all sets. Products without an imported family are skipped.

To bring in more data, widen the scope and rerun the job. The [existing-product setting](./import-product#existing-products) controls updates. With **Create only**, the configurable import can still link and trim existing variants.

## Cached Lists & Permissions

- The lists load when you open a dropdown. Saved selections display by name. If Magento cannot be reached, check the credential and click **Retry**.
- The dropdowns cache Magento attribute sets and attributes for faster loading. If a new attribute set or attribute was just added in Magento and does not appear yet, retry or reload the list after cache expiry.
- Access to the **Import Scope** tab follows the **Attribute Mapping** view and edit permissions under **Settings > Roles** (or Credential **Edit** permission). Without edit permission, the tab opens in read-only mode.
