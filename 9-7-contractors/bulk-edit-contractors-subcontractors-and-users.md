# Bulk Edit Contractors, Subcontractors and Users

Bulk edit lets administrators update many contractors, subcontractors or users in one action, instead of record by record. You select the records, open **Bulk edit**, and change only the fields that you need. Where the selected records differ, the form shows how many values there are and keeps them as they are, so nothing is silently overwritten.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that can edit contractors, subcontractors or users.
* To bulk edit users, open **Management** > **Organization & access** > **Manage users**. Management asks for a verification code sent to your email address.

## Feature overview

* **One form for many records**: The **Bulk edit** window shows the number of records that you edit, for example **Editing 3 contractors**, and all their fields, grouped by section.
* **Values badge**: Where the selected records have different values, the field shows a badge such as **3 values**. Point to the badge to see each value and how many records have it.
* **Keep current values**: Every field starts with **Keep current values**. Only the fields that you change are written.
* **Mixed**: For a switch, **Mixed** and **Different values** mean that the records differ. The switch is left untouched unless you change it.
* **Change counter**: The bottom of the window counts what will change, for example **1 field × 3 contractors**. **Changed only** shows only the fields that you changed.
* **Find a field and saved field sets**: Use **All sections** and **Find a field** to reach a field quickly, and **Saved field sets** to reuse a set of fields that you often edit.

![The Contractors page with 3 contractors ticked and the Actions menu open on Bulk edit](../.gitbook/assets/BulkEdit_001.jpg)

## Bulk edit contractors

1. On the **Contractors** page, tick the contractors that you want to update.
2. Click **Actions**, and then click **Bulk edit**. The **Bulk edit** window opens, for example with **Editing 3 contractors**.

   ![The Bulk edit window, Editing 3 contractors, with the 3 values and 2 values badges and Keep current values in each field](../.gitbook/assets/BulkEdit_002.jpg)

3. To see the current values of a field, point to its badge, for example **2 values** next to **Mission types**.

   ![The Mission types badge, with the list of its values and the number of contractors for each value](../.gitbook/assets/BulkEdit_004.jpg)

4. Change only the fields that you need. For example, open **Agency** and choose one agency for the three contractors. The changed field is highlighted, and the undo arrow next to it restores **Keep current values**.
5. Check the counter at the bottom, for example **1 field × 3 contractors**, and then click **Save**. To leave without changing anything, click **Cancel**.

![The Agency field set to Georgia, Changed only (1), and 1 field × 3 contractors with the Save button](../.gitbook/assets/BulkEdit_003.jpg)

### Result

The changed fields are written to every selected contractor. The other fields, including configurations and notification settings in the same form, keep their current values. Nothing is written until you click **Save**.

## Bulk edit subcontractors

1. On the **Subcontractors** page, tick the subcontractors that you want to update.
2. Click **Actions**, and then click **Bulk edit**.
3. Change the fields that you need, for example **Agency**, **Mission types**, **Qualifications**, **Mission edit configuration** or **Number of allocated web users**.
4. Click **Save**, or **Cancel** to leave without changing anything.

![The Bulk edit window, Editing 3 subcontractors, with the Agency, Mission types, Qualifications, Mission edit configuration and Number of allocated web users fields](../.gitbook/assets/BulkEdit_005.jpg)

### Result

The subcontractors are updated in one action, the same way as the contractors.

## Bulk edit users

The images in this section come from the feature video. The personal data of the users is blurred.

1. Go to **Management** > **Organization & access** > **Manage users**, and tick the users that you want to update.
2. Click **Actions**, and then click **Bulk edit**.

   ![The Manage users page with 3 users ticked and the Actions menu open on Bulk edit](../.gitbook/assets/BulkEdit_006.jpg)

3. Change the fields that you need: **User information**, **Access**, such as the **Profile**, **Web access** and **Mobile access**, and **Agencies & zones**.

   ![The Bulk edit window, Editing 3 users, with First name, Last name, User status, Profile and Web access](../.gitbook/assets/BulkEdit_007.jpg)

4. Leave the fields marked **Mixed** or **Different values** as they are if you don't want to change them: they are left untouched.
5. Click **Apply**, or **Cancel** to leave without changing anything.

![The Mobile access field marked Mixed with Different values, and the Agencies and Zones fields with Different values](../.gitbook/assets/BulkEdit_008.jpg)

### Result

The selected users are updated in one action. Mixed values are left untouched, so nothing is silently overwritten.

## Tips

{% hint style="info" %}
**Check Changed only before you save**: Click **Changed only** to review the fields that you changed, and check the counter at the bottom, before you click **Save** or **Apply**.
{% endhint %}

{% hint style="info" %}
**No more Excel round trips**: Use bulk edit instead of exporting the records to Excel and importing them back, to keep the same settings across dozens of records in a single action.
{% endhint %}

## Related topics

* [Contractors](README.md)
* [Subcontractor Management](../10-8-subcontractor-management/README.md)
* [Manage Users](../7-5-manage-users/README.md)
* [Winter Release 2027](../winter-release-2027/winter-release-2027.md)
