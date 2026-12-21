# Saved Export Column Templates

Saved export column templates let planners and dispatchers save a column selection as a named template, right from the export settings. For a recurring report, you choose the columns once, and at export time you just pick the template instead of selecting columns again from about two hundred fields.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that has access to the list that you want to export, such as the **Missions** page. In the newer interface, this page is called **Shipments**.
* Select the rows that you want to export, and then click **Export**. The **Export data** window opens. See [Configurable Export Scope](configurable-export-scope.md).

## Feature overview

* **Saved configurations**: The templates are listed under **Saved configurations** in the **Export data** window, for example **Billing**, **DC daily report** and **Subcontractor**.
* **Column count and who can use it**: Each template shows its number of columns, for example **3 columns** or **192 columns**, and who can use it: **Only me**, **Internal users** or **Everyone**.
* **New configuration**: Saves the column selection as a new template, with a **Name** and **Who can use it**.
* **Rename, duplicate and delete**: The pencil, copy and trash icons next to the template name keep your library organized.

![The Export data window with the Billing saved configuration selected, 3 columns, Only me](../../.gitbook/assets/SavedExportTemplates_001.jpg)

## Save a column selection as a template

1. In the **Export data** window, click **New configuration**.
2. In **Name**, type a name for the template, for example **Weekly dispatch**.
3. In **Who can use it**, choose **Only me**, **Internal users** or **Everyone**.
4. Choose the columns: select fields in **Available fields** and click **Add**, or select fields in **Displayed fields** and click **Remove**. Use the arrows to reorder the displayed fields.
5. Click **Save configuration**. To leave without saving, click **Cancel**.

![The New configuration form with the Name and Who can use it fields, and Untitled configuration Not saved yet in the list](../../.gitbook/assets/SavedExportTemplates_003.jpg)

### Result

The template appears under **Saved configurations**, with its number of columns and who can use it.

## Export with a template

1. Select the rows, and then click **Export**.
2. In the **Export data** window, under **Saved configurations**, click the template, for example **DC daily report**.
3. Click **Export**.

![The DC daily report saved configuration with 192 columns, for internal users](../../.gitbook/assets/SavedExportTemplates_002.jpg)

### Result

The file contains the columns of the template, in the order of the template. You switch templates in one click, for example **Billing** with 3 columns for billing, or **DC daily report** with 192 columns for a full daily report for the depot.

## Rename or delete a template

1. Under **Saved configurations**, click the template.
2. To rename it or change its columns, click the pencil icon, make your changes, and then click **Save changes**.
3. To delete it, click the trash icon, and then confirm with **Delete**.

For all the options, including duplicating a template, see [Configurable Export Scope](configurable-export-scope.md).

## Tips

{% hint style="info" %}
**One template for each recurring report**: Create a template for each report that you export regularly, so that every export has the same columns and none is missed.
{% endhint %}

{% hint style="info" %}
**Share the team templates**: Set **Who can use it** to **Internal users** for the reports that your whole team exports, and keep **Only me** for your personal templates.
{% endhint %}

## Related topics

* [Configurable Export Scope](configurable-export-scope.md)
* [Understanding the Missions Page](README.md)
* [Winter Release 2027](../../winter-release-2027/winter-release-2027.md)
