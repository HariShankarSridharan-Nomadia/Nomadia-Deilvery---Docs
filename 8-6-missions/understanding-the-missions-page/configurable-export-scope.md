# Configurable Export Scope

Configurable export scope lets you choose which columns go into the file when you export a list. In the **Export data** window, you export the columns that are visible in the table, all the columns, or a saved configuration, and you can add, remove and reorder the fields before you export.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that has access to the list that you want to export, such as the **Missions** page. In the newer interface, this page is called **Shipments**.
* Arrange the columns of the table as you need them. See [Excel-Style Column Filters](excel-style-column-filters.md).
* Select the rows that you want to export. The **Export** action is available only when rows are selected.

![The Shipments page with three shipments selected and the Export button in the toolbar](../../.gitbook/assets/ExportScope_001.jpg)

## Feature overview

* **Export data window**: When you click **Export**, a window lets you choose which columns to include in the file. The line **Rows selected** shows how many rows you export.
* **Visible columns**: Exports the columns that are shown in the table. The **Displayed fields** list is the list of columns in the file, from the leftmost column to the last one.
* **All columns**: Exports every column, including the columns that you have hidden from the table.
* **Saved configurations**: Named column sets, for example **Billing** or **DC daily report**. Each one shows its number of columns and who can use it: **Only me**, **Internal users** or **Everyone**.
* **Field selection**: The **Available fields** list contains the columns that are not in the file yet. The **Displayed fields** list contains the columns that are in the file. Use **Add** and **Remove** to move fields from one list to the other, search for a field, filter by category, or reorder the displayed fields. Click **Reset** to return to the original column set.

## Open the Export data window

1. On the **Missions** page, select the missions that you want to export.
2. Click **Export** in the toolbar, or click **Actions** and then, under **Documents & data**, click **Export**.

![The Export action under Documents and data in the Actions menu](../../.gitbook/assets/ExportScope_002.jpg)

### Result

The **Export data** window opens on the **Visible columns** tab.

## Export the visible columns

1. In the **Export data** window, click **Visible columns**.
2. Optionally, adjust the fields. Select fields in **Available fields** and click **Add**, or select fields in **Displayed fields** and click **Remove**. To change the order of the columns, select fields and use the arrows next to the **Displayed fields** list.
3. Click **Export**.

### Result

Nomadia Delivery exports the rows that you selected with the columns that are in the **Displayed fields** list. In the example, the file contains the 190 visible columns.

![The Export data window on the Visible columns tab](../../.gitbook/assets/ExportScope_003.jpg)

## Export all columns

1. In the **Export data** window, click **All columns**.
2. Click **Export**.

### Result

Nomadia Delivery exports the rows that you selected with every column, including the hidden columns. In the example, the file contains 201 columns, and the **Available fields** list is empty because every field is already in the file.

![The Export data window on the All columns tab](../../.gitbook/assets/ExportScope_004.jpg)

## Export with a saved configuration

1. In the **Export data** window, under **Saved configurations**, click the configuration that you want, for example **Billing**.
2. Optionally, click the drop-down list next to the name to choose who can use the configuration: **Only me**, **Internal users** or **Everyone**.
3. Click **Export**.

### Result

Nomadia Delivery exports the rows that you selected with the columns of the configuration. In the example, the **Billing** configuration contains 3 columns: **Branch**, **Assigned Hub (Hub)** and **AssignedTransporttaion (Flow)**.

![The Export data window with the Billing saved configuration](../../.gitbook/assets/ExportScope_005.jpg)

## Tips

{% hint style="info" %}
**Keep the complete data for integrations**: Use **All columns** when you load the file into another system, so that no column is missing, even the ones that you have hidden on screen.
{% endhint %}

{% hint style="info" %}
**Reuse a recurring export**: Use a saved configuration for a report that you export often, so that you do not select the fields each time. Set it to **Internal users** or **Everyone** to share it with your colleagues.
{% endhint %}

## Related topics

* [Understanding the Missions Page](README.md)
* [Excel-Style Column Filters](excel-style-column-filters.md)
* [Shift-Click Range Selection](shift-click-range-selection.md)
* [Winter Release 2027](../../winter-release-2027/winter-release-2027.md)
