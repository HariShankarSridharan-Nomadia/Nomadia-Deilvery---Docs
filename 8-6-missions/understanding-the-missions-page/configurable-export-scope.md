# Configurable Export Scope

Configurable export scope lets you choose which columns go into the file when you export a list. You export only the columns that you see in the table, or the complete dataset with the hidden columns, and Nomadia Delivery remembers your choice for the next export.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that has access to the list that you want to export, such as the **Missions** page.
* Arrange the columns of the table as you need them. See [Excel-Style Column Filters](excel-style-column-filters.md).
* Select the rows that you want to export. The **Export** action of the **Actions** menu, under **Documents & data**, is available only when rows are selected.

![The Actions menu of the Missions page with the Export action under Documents and data](../../.gitbook/assets/ExportScope_Actions_001.jpg)

## Feature overview

* **Export missions window**: When you click **Export**, a window asks which columns to include in the file.
* **Visible columns only**: Exports only the columns shown in the table, for example **The 5 columns shown in the table**. The file matches your screen, column for column.
* **Full export**: Exports every column, including the columns that you have hidden from view, for example **All 14 columns, including hidden ones**.
* **Remembered choice**: Nomadia Delivery remembers your last choice for each object type, for example **Full export** for missions and **Visible columns only** for returns. The next time, your preference is already selected.
* **Available lists**: The export scope works for **Missions**, **Returns**, **Fulfillment**, **Contractors**, **Subcontractors**, **Users**, **Address lists**, **PUDOs** and **Zones**, in Nomadia Delivery and in TourSolver.

![The Export missions window with Visible columns only and Full export](../../.gitbook/assets/ExportScope_001.jpg)

## Export the visible columns only

1. On the **Missions** page, select the missions that you want to export.
2. Click **Actions**, and then, under **Documents & data**, click **Export**.

![The Export action in the Actions menu, with three missions selected](../../.gitbook/assets/ExportScope_002.jpg)

3. In the **Export missions** window, select **Visible columns only**.
4. Click **Export**.

### Result

The file, for example **missions-export.csv**, contains the same columns as your table.

![The export file with the same 5 columns as the table](../../.gitbook/assets/ExportScope_003.jpg)

## Export the full dataset

1. Select the missions, click **Actions**, and then click **Export**.
2. In the **Export missions** window, select **Full export**.
3. Click **Export**.

### Result

The file contains every column, including the columns that are hidden in the table, for example **Sub-status**, **Customer**, **Address**, **City**, **Postcode**, **Time window**, **Weight (kg)**, **Parcels** and **Deliverer**.

![The export file with all 14 columns, the hidden columns highlighted](../../.gitbook/assets/ExportScope_004.jpg)

## Export again with your saved choice

1. The next time that you export missions, click **Actions**, and then click **Export**.

### Result

The **Export missions** window opens with your last choice already selected, for example **Full export**. Click **Export** to download the file, without any setup.

![The Export missions window with Full export already selected](../../.gitbook/assets/ExportScope_005.jpg)

## Tips

{% hint style="info" %}
**Share a focused file**: Use **Visible columns only** when you send a file to a colleague, so that it contains only the columns that matter for the task in front of you.
{% endhint %}

{% hint style="info" %}
**Keep the complete data for integrations**: Use **Full export** when you load the file into another system, so that no column is missing, even the ones that you have hidden on screen.
{% endhint %}

## Related topics

* [Understanding the Missions Page](README.md)
* [Excel-Style Column Filters](excel-style-column-filters.md)
* [Shift-Click Range Selection](shift-click-range-selection.md)
* [Winter Release 2027](../../winter-release-2027/winter-release-2027.md)
