# Mission Concurrent Edit Guard

The Mission Concurrent Edit Guard protects your work when several people use the same mission at the same time. When you save a mission that another user or process has changed since you opened it, Nomadia Delivery shows you what changed and lets you load the latest version, so that no change is silently lost or overwritten.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that can edit missions on the **Missions** page. In the newer interface, this page is called **Shipments**, and the dialog uses the word *shipment*.
* Open the mission that you want to edit. Dispatchers and planners often work on the same missions at the same time, so the guard is useful as soon as more than one person edits a mission.

## Feature overview

* **Check on Save**: When you click **Save**, Nomadia Delivery checks whether the mission has changed since you opened it.
* **Shipment modified window**: If it has, the **Shipment modified** window explains that another user or process changed the mission since you opened it. It lists each field that changed, with the **Value when you opened it**, the value **Now** saved on the server, and **Your unsaved value**.
* **Load and re-apply selected**: Loads the latest version and re-applies your unsaved changes for the fields that you leave selected. The number in brackets is the number of selected fields.
* **Load latest version**: Loads the latest version without re-applying your unsaved changes.
* **Field selection**: Each field in the list has a check box, so you choose which of your unsaved values replace the saved ones. Your values marked with a pencil replace the saved values if you re-apply your changes.

## Save a mission that a colleague has changed

In this example, you open a mission and its **Storage container** field is empty. Meanwhile, a colleague selects the storage container **PAL-2026-001** on the same mission and saves it.

![The mission form as you opened it, with the Storage container field empty](../.gitbook/assets/ConcurrentEditGuard_001.jpg)

![The same mission in your colleague's session, with PAL-2026-001 in the Storage container field](../.gitbook/assets/ConcurrentEditGuard_002.jpg)

1. In your own form, which is still open on the earlier version, change the **Storage container** field, for example to **001**.
2. Click **Save**.

### Result

Nomadia Delivery detects that the mission has changed since you opened it, and the **Shipment modified** window opens. In the example, the **Storage container** field was empty when you opened it and is now **PAL-2026-001**. The **Container type** field also changed, to **Pallet**, because of your colleague's container. Your unsaved value is **001**.

![The Shipment modified window with the changed fields and the Load and re-apply selected and Load latest version buttons](../.gitbook/assets/ConcurrentEditGuard_003.jpg)

## Load the latest version and re-apply your changes

1. In the **Shipment modified** window, leave selected the check box of each field for which you want to keep your unsaved value.
2. Click **Load and re-apply selected**.

### Result

The window closes, and the form shows the latest version of the mission, including your colleague's change, for example the **Pallet** container type. Your selected value, for example **001**, is applied again in the form but is not saved yet.

![The mission form after the reload, with the Pallet container type and your value 001 re-applied](../.gitbook/assets/ConcurrentEditGuard_004.jpg)

3. Check the form, then click **Save** to save the mission.

## Load the latest version without your changes

1. In the **Shipment modified** window, click **Load latest version**.

### Result

The form shows the latest version of the mission, as your colleague saved it. Your unsaved values are not re-applied.

## Tips

{% hint style="info" %}
**Expect the check when you save**: Nomadia Delivery checks the mission when you click **Save**. Your open form is not refreshed in the background, so a change that a colleague saved appears when you load the latest version.
{% endhint %}

{% hint style="info" %}
**Keep only the values that you want**: Clear the check box of a field when you prefer the value that your colleague saved, and re-apply only your other changes.
{% endhint %}

## Related topics

* [Missions](README.md)
* [Mission Change History](mission-change-history.md)
* [Understanding the Missions Page](understanding-the-missions-page/README.md)
* [Winter Release 2027](../winter-release-2027/winter-release-2027.md)
