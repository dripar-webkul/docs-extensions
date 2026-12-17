# Setting Up ERPNext Credentials

Once the connector is installed, the next step is to connect your ERPNext instance to UnoPim. This is done by entering your ERPNext API details inside the UnoPim dashboard.

You can connect **multiple ERPNext sites** by creating a separate set of credentials for each one.

## Step 1 - Open the Credentials Page

Log in to your UnoPim dashboard and navigate to **ERPNext → Credentials**, then click **Add Credential**.

![Credentials list](./assets/import/Credentials-page.png)

## Step 2 - Enter Your ERPNext Connection Details

Fill in the following fields to establish the connection:

| Field | What to enter |
|---|---|
| **Base URL** | The root URL of your ERPNext site (e.g., `https://your-company.erpnext.com`). Must be unique across credentials. |
| **API Key** | The API Key generated for your ERPNext user. |
| **API Secret** | The API Secret generated alongside the API Key. |
| **Active** | Only active credentials are listed in the **Credential** dropdown of export and import jobs (shown by Base URL). Jobs already saved with this credential still run when it is inactive. |

![Add ERPNext Credential](./assets/credentils/create_credenetils.png)

> [!WARNING]
> Enter only the site root. Do not add `/app`, `/desk`, or `/api` - the connector appends `/api/resource` and `/api/method` itself, so a URL with a path fails with **ERPNext API not found at this URL.** A trailing `/` is removed automatically.

> [!NOTE]
> The channel, locale, and currency are not part of the credential. You choose them on each export or import job.

> **Note:** Don't have your API Key and Secret yet? See [ERPNext Setup](./erpnext-setup.md) for how to generate them in ERPNext.

## Step 3 - Save and Verify the Connection

Click **Save**. UnoPim calls your ERPNext site with the details you entered before it stores them. The credential is saved only if the call succeeds. Otherwise one of these errors is shown and nothing is saved:

| Error | Likely cause |
|---|---|
| **Invalid API key or secret.** | Wrong key or secret, or the keys were regenerated in ERPNext. |
| **ERPNext site is suspended.** | The ERPNext / Frappe Cloud plan has expired. |
| **ERPNext API not found at this URL.** | The Base URL is wrong or contains a path. |
| **Cannot reach ERPNext.** | The site is offline or not reachable from the UnoPim server. |
| **ERPNext is unavailable.** | ERPNext returned a server error. Try again later. |

Once saved, your ERPNext instance is connected to UnoPim and ready for export and import jobs.

## Edit a Credential

Click the edit icon to open the credential. Leave **API Secret** blank to keep the saved value. UnoPim verifies the connection on every save.

![Edit ERPNext Credential](./assets/credentils/Edit-ERPNext-Credential.png)

The other tabs configure mappings for this credential:

- **ERPNext Attribute Mapping** - item fields, media slots and the brand attribute.

![Attribute and brand mapping](./assets/credentils/Edit-ERPNext-Credential-attribute-and-brand-mapping.png)

- **Category Mapping** - map ERPNext Item Group fields to UnoPim category attributes (Item Group name is required).

![Category mapping](./assets/credentils/Edit-ERPNext-Credential-category-mapping.png)

- **Custom Fields** - configure [custom fields](./other-mappings.md#custom-attribute-mapping) on the ERPNext Item doctype.
- **History** - review past changes, with old and new values.

![History](./assets/credentils/Edit-ERPNext-Credential-history-changes-in-credentils.png)
