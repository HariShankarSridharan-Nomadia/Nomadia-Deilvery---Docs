# Manage Document Templates

**Manage Templates for Mission documents**

The Manage Document Templates feature allows administrators and back-office users to create, configure, and maintain reusable templates for documents such as delivery slips, invoices, proof of delivery, and task reports. These templates standardize documentation across operations and ensure consistency in branding, structure, and required information. You can design your own templates to replace the default one.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that has access to the **Configuration** page.
* Open **Configuration**, click **Configuration Menu**, and under **Customization**, click **Document Templates**.
* To import a template, have a valid file available on your local system.

## Feature overview

<table data-header-hidden><thead><tr><th valign="top"></th><th valign="top"></th></tr></thead><tbody><tr><td valign="top">Templates</td><td valign="top">Associated Variables</td></tr><tr><td valign="top">Route sheet</td><td valign="top">Mission, Route</td></tr><tr><td valign="top">Loading sheet</td><td valign="top">Mission, Route</td></tr><tr><td valign="top">Mission sheet</td><td valign="top">Mission</td></tr><tr><td valign="top">Sticker sheet</td><td valign="top">Mission</td></tr><tr><td valign="top">Consignment notes</td><td valign="top">Mission, Agency, Contractor, Company, Vehicle, Delivery Man, Custom Data, Documents, Status Changes</td></tr><tr><td valign="top">Visit Report</td><td valign="top">Mission Open Order</td></tr><tr><td valign="top">Small Stickers Sheet</td><td valign="top">Mission</td></tr></tbody></table>

## Supported mission types

Not every document includes every mission type. For example, the loading sheet lists only the delivery missions of a route, and no consignment note (eCMR) is generated for visit missions.

| Document | Delivery | Pickup | Chained pickup and delivery | Cross docking | Visit | Drop shipping |
| --- | --- | --- | --- | --- | --- | --- |
| Sticker labels | Yes | Yes | Yes | Yes | Yes | Yes |
| Mission extract | Yes | Yes | Yes | Yes | Yes | Yes |
| Route sheet | Yes | Yes | Not confirmed | Yes | Yes | Not confirmed |
| Loading sheet | Yes | No | Not confirmed | No | No | Not confirmed |
| Consignment note (eCMR) | Yes | Yes | Not confirmed | Yes | No | Not confirmed |

Only **Sticker templates** have a **Mission Type** setting, which limits a template to some mission types. For the full matrix, including the visit report, the reception report and the pickup manifest, see [Document Support by Mission Type](document-support-by-mission-type.md).

## Download a document template

1. Go to **Configuration**.
2. Click **Configuration Menu**.
3. Under **Customization**, click **Document Templates**.
4. Select the desired document from the list.

<figure><img src="../.gitbook/assets/image (45) (1) (1).png" alt=""><figcaption></figcaption></figure>

5. Click the **Actions** dropdown menu.
6. Click **Download**.

<figure><img src="../.gitbook/assets/image (46) (1) (1).png" alt=""><figcaption></figcaption></figure>

### Result

The document templates are downloaded successfully.

<figure><img src="../.gitbook/assets/image (121) (1).png" alt=""><figcaption></figcaption></figure>

## Edit a document template

1. Go to **Configuration**.
2. Click **Configuration Menu**.
3. Under **Customization**, click **Document Templates**.
4. Select the desired document from the list.
5. Click the **Actions** dropdown menu.
6. Click **Edit**.

<figure><img src="../.gitbook/assets/image (48) (1) (1).png" alt=""><figcaption></figcaption></figure>

7. Edit the information as needed.

<figure><img src="../.gitbook/assets/image (56) (1).png" alt=""><figcaption></figcaption></figure>

8. Click **Save**.

<figure><img src="../.gitbook/assets/image (57) (1).png" alt=""><figcaption></figcaption></figure>

## Import a document template

1. Go to **Configuration**.

<figure><img src="../.gitbook/assets/image (58) (1).png" alt=""><figcaption></figcaption></figure>

2. Click **Configuration Menu**.
3. Under **Customization**, click **Document Templates**.

<figure><img src="../.gitbook/assets/image (59) (1).png" alt=""><figcaption></figcaption></figure>

4. Click the **Actions** dropdown menu.
5. Click **Import**.

<figure><img src="../.gitbook/assets/image (60) (1).png" alt=""><figcaption></figcaption></figure>

6. Click **Browse Computer** to upload the file.
7. Select a valid file from a local system.

<figure><img src="../.gitbook/assets/image (62) (1).png" alt=""><figcaption></figcaption></figure>

### Result

The document templates are imported successfully.

<figure><img src="../.gitbook/assets/image (63) (1).png" alt=""><figcaption></figcaption></figure>

## Enable/Disable a document template

1. Go to **Configuration**.
2. Click **Configuration Menu**.
3. Under **Customization**, click **Document Templates**.
4. Select the desired document from the list.
5. Click the **Actions** dropdown menu.
6. Click **Enable/Disable**.

<figure><img src="../.gitbook/assets/image (64) (1).png" alt=""><figcaption></figcaption></figure>

### Result

The document templates are enabled or disabled successfully.

## Delete a document template

1. Go to **Configuration**.
2. Click **Configuration Menu**.
3. Under **Customization**, click **Document Templates**.
4. Select the desired document from the list.
5. Click the **Actions** dropdown menu.
6. Click **Delete**.

<figure><img src="../.gitbook/assets/image (65) (1).png" alt=""><figcaption></figcaption></figure>

### Result

The document templates are deleted successfully.

<figure><img src="../.gitbook/assets/image (66) (1).png" alt=""><figcaption></figcaption></figure>

## Show/Hide default templates

1. Go to **Configuration**.
2. Click **Configuration Menu**.
3. Under **Customization**, click **Document Templates**.
4. Select the desired document from the list.
5. Click the **Actions** dropdown menu.
6. Click **Show/Hide Default Template**.

<figure><img src="../.gitbook/assets/image (67) (1).png" alt=""><figcaption></figcaption></figure>

## Tips

{% hint style="info" %}
**Replace the default**: You can design your own templates to replace the default one, which keeps branding, structure, and required information consistent across operations.
{% endhint %}

{% hint style="warning" %}
**Default templates**: Default templates are enabled by default and cannot be disabled, modified, or deleted. To customize one, download it and edit the copy, as described in [Customizing Word Templates](customizing-word-templates.md).
{% endhint %}

## Related topics

* [Customizing Word Templates](customizing-word-templates.md)
* [Accessing eCMR](accessing-ecmr.md)
* [QR Codes on Mission Extracts](qr-codes-on-mission-extracts.md)
* [Document Support by Mission Type](document-support-by-mission-type.md)
* [AI Document Template Import](ai-document-template-import.md)
