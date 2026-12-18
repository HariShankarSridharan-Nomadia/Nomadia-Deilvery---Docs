# Mission Concurrent Edit Guard

The Mission Concurrent Edit Guard protects your work when several people use the same mission at the same time. When you click **Edit** on a mission that another user has changed since you opened the list, Nomadia Delivery warns you and asks you to reload the latest version first, so that no change is silently lost or overwritten.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that can edit missions on the **Missions** page.
* Open the **Missions** page. Dispatchers and planners often work on the same missions at the same time, so the guard is useful as soon as more than one person edits a mission.

## Feature overview

* **Check on Edit**: When you click **Edit** on a mission, Nomadia Delivery checks whether the mission has changed since you opened it. It compares the version loaded in your list with the version on the server.
* **Warning window**: If the two versions do not match, the **Mission modified by another user** window explains that another user has changed the mission since you opened it. It asks you to reload the latest version before editing, so that their changes are not overwritten.
* **Reload latest version**: One click on **Reload latest version** brings in your colleague's change.
* **Cancel**: Click **Cancel** if you do not want to reload the mission now.
* **No background polling**: The check runs only at the moment of editing. Nomadia Delivery does not poll in the background, and every conflict is still caught.

## Edit a mission that a colleague has changed

In this example, you have the **Missions** page open. Meanwhile, a colleague assigns the storage container **RACK-B12** to the mission **727878249-c19c0c24** and saves the change. Your list does not change on its own, so the **Storage container** column of that mission is still empty on your screen.

![The Missions page, with the Storage container column still empty for the three missions](../.gitbook/assets/ConcurrentEditGuard_001.jpg)

1. In the **Missions** table, click the pencil icon at the start of the row of the mission that you want to edit.

### Result

Nomadia Delivery checks whether the mission has changed since you opened it. The versions do not match, so the **Mission modified by another user** window opens. It tells you that the mission, for example **727878249-c19c0c24**, has been changed by another user since you opened it, and it asks you to reload the latest version before editing.

![The Mission modified by another user window, with the Cancel and Reload latest version buttons](../.gitbook/assets/ConcurrentEditGuard_002.jpg)

## Reload the latest version

1. In the **Mission modified by another user** window, click **Reload latest version**.

### Result

Nomadia Delivery brings in your colleague's change. The **Storage container** column of the mission now shows **RACK-B12**.

![The Missions table after the reload, with RACK-B12 in the Storage container column](../.gitbook/assets/ConcurrentEditGuard_003.jpg)

2. Edit the mission as you need. The **Mission Information** section shows the current record, with the value that your colleague saved, for example **RACK-B12**.

### Result

You edit the current record, and your colleague's change is kept. Nothing is overwritten.

![The Mission Information section with RACK-B12 in the Storage container field](../.gitbook/assets/ConcurrentEditGuard_004.jpg)

## Close the window without reloading

1. In the **Mission modified by another user** window, click **Cancel**.

### Result

The window closes, and the mission is not reloaded.

## Tips

{% hint style="info" %}
**Expect the check at the moment you edit**: Nomadia Delivery checks the mission only when you click **Edit**. Your list is not refreshed in the background, so a change that a colleague saved appears when you reload the latest version.
{% endhint %}

{% hint style="info" %}
**Edit with confidence**: Dispatchers and contractors can edit the same records, because no change is silently lost.
{% endhint %}

## Related topics

* [Missions](README.md)
* [Understanding the Missions Page](understanding-the-missions-page/README.md)
* [Winter Release 2027](../winter-release-2027/winter-release-2027.md)
