# Mission Change History

When a delivery is questioned, you need to know what changed, when, and who changed it. The **Changes** tab of a mission's shipment record shows the full change history of the mission: who made each change, when, from where, and the value of each field before and after. So when a customer asks why a delivery moved, you can check for yourself in moments, and export the history.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that can open missions on the **Missions** page. In the newer interface, this page is called **Shipments**, and the history uses the word *shipment*.
* Find the mission that you want to check, for example with its shipment number.

## Feature overview

* **Changes tab**: The last tab of the shipment record. It lists the changes to the mission from the most recent to the oldest, grouped by day.
* **Entry header**: Each entry shows who made the change, the time, and the source, for example **Transporter Sarah updated 1 field, 7:14 PM · via Back office**. An **Updated** badge marks a change, and a **Created** badge marks the creation of the mission.
* **Before and after**: Below the header, each changed field is listed with its value **Before** and **After**. An empty value shows as **Not set**.
* **Grouped changes**: When you change several fields in one save, they stay together in a single entry, so the log is easy to scan.
* **Custom fields**: Your custom fields are tracked too, right beside the standard fields.
* **Source**: The source shows how the change happened: in the back office, by scan, by import, through the API, by bulk edit, or on mobile.
* **Values at creation**: The **Created** entry lists the value of each field when the mission was created.
* **Export**: Exports the change history of the mission.

## Open the change history of a mission

1. On the **Missions** page (**Shipments** in the newer interface), click the pencil icon of the mission to open its shipment record.

![The shipment record of a mission, with the Changes tab at the bottom of the tab list](../.gitbook/assets/MissionHistory_001.jpg)

2. In the tab list on the left, click **Changes**.

### Result

The **Changes** tab opens with the history of the mission, under the date of each day. In the example, **Transporter Sarah updated 1 field** at 7:14 PM via the back office: the **Scheduled driver** field went from **Not set** to **User1 Albert**.

![The Changes tab with the entries of the mission and the before and after values of the Scheduled driver field](../.gitbook/assets/MissionHistory_002.jpg)

## Read an entry

1. In the entry header, check who made the change, the time, and the source after **via**.
2. Under **Field**, **Before** and **After**, check the value of each changed field before and after the change.

When you change several fields in one save, they appear together in one entry, for example **updated 5 fields**. Custom fields appear with the standard fields, with the label **Custom field** above their name. Fields of the delivery point appear with the label **Delivery point** above their name.

![Illustration of one entry with five fields changed in one save, including the Cold chain custom field](../.gitbook/assets/MissionHistory_004.jpg)

## Find out where a change came from

1. In the entry header, check the source after **via**.

| Source | How the change happened |
| ------ | ----------------------- |
| **Back office** | A user changed the mission in the back office. |
| **Scan** | A driver scanned a parcel, for example when loading it. |
| **Import** | The mission was updated by a file import. |
| **API** | An external system updated the mission through the API. |
| **Bulk edit** | A user changed several missions at once with **Bulk edit**. |
| **Mobile** | A driver updated the mission in the mobile app, for example on delivery. |

![Illustration of one entry for each source: Back office, Scan, Import, API, Bulk edit and Mobile](../.gitbook/assets/MissionHistory_005.jpg)

{% hint style="info" %}
**Changes made by people**: Optimization runs and arrival time (ETA) recalculations are made automatically by the system and are left out of the history, so you see the changes that people made.
{% endhint %}

![Illustration of what is left out of the history (optimization runs and ETA recalculations) and what is in it](../.gitbook/assets/MissionHistory_006.jpg)

## Check the values at creation

1. Scroll down to the **Created** entry, at the bottom of the history.
2. Under **Values at creation**, check the value of each field when the mission was created, for example the delivery address, city and postal code.

![The Created entry with the Values at creation of the mission](../.gitbook/assets/MissionHistory_003.jpg)

## Export the change history

1. At the top of the **Changes** tab, click **Export**.

### Result

The change history of the mission is exported, so that you can share it, for example with a customer who asks why a delivery moved.

## Tips

{% hint style="info" %}
**Answer a customer quickly**: When a customer asks why a delivery moved, open the **Changes** tab and look for the change to the **Delivery asked date** or **Scheduled driver** field. The entry tells you who changed it, when and how.
{% endhint %}

{% hint style="info" %}
**Use the mission log for the execution events**: The **Changes** tab shows the changes to the mission data. For delivery events such as loading, delivery, signatures and photos, use the [Mission Logs](mission-logs.md).
{% endhint %}

## Related topics

* [Missions](README.md)
* [Mission Logs](mission-logs.md)
* [Mission Concurrent Edit Guard](mission-concurrent-edit-guard.md)
* [Redesigned Missions, Routes and Forms](redesigned-missions-routes-and-forms.md)
* [View a Mission information](understanding-the-missions-page/view-a-mission-information.md)
* [Winter Release 2027](../winter-release-2027/winter-release-2027.md)
