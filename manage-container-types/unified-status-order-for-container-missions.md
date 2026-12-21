# Unified Status Order for Container Missions

The unified status order lets a back-office administrator define one status ranking for the whole account. Nomadia Delivery applies it automatically to every child mission inside your containers, so that you no longer set up the status order of each container type, and every mission and parcel shows the same status list in the back office and in the logistics portal.

## Before you begin

* Sign in to **Nomadia Delivery** with an administrator profile that has access to the **Configuration** page.
* Your shipments travel in containers, for example boxes, cardboard boxes, pallets and parcels. The container types are listed in **Configuration** > **Goods & containers** > **Container types**. See [Manage Container Types](README.md).

![The Container types page with the BOX, CARDBOARD, PALLET and PARCEL container types](../.gitbook/assets/StatusOrder_Containers_001.jpg)

* The statuses and their labels are listed in **Configuration** > **Terminology & labels** > **Customize status labels**.

![The Customize status labels page with the Color, Status, Alias and Translations of each status](../.gitbook/assets/StatusOrder_Labels_001.jpg)

## Feature overview

* **One status order for the account**: The **Status order** panel, marked **Account level**, ranks the statuses once for the whole account, for example **Waiting**, **Received**, **To be loaded**, **Loaded**, **To be delivered**, **Delivered** and **Not delivered**.
* **Hidden statuses**: The same place holds a list of hidden statuses, so that the statuses that nobody needs, for example **To be visited**, **Visited** and **Not visited**, stay out of sight.
* **Applied to every child mission**: The order is applied automatically to every child mission inside your containers. Each container type shows **Inherited, no setup**.
* **No setup per container type**: Before, each container type needed its own status setup, and an administrator had to revisit every container type, one by one, whenever the status order changed.
* **One coherent experience**: Every mission and parcel shows the same status list, in the back office and in the logistics portal.

![Before: an administrator had to edit the status order of the BOX, CARDBOARD, PALLET and PARCEL container types one by one](../.gitbook/assets/StatusOrder_001.jpg)

## Define the account status order

1. Open the **Status order** panel, marked **Account level**.
2. Rank the statuses in the order that you want, from the first status of a mission to the last one.

![The account-level Status order panel with ten ranked statuses and an empty Hidden statuses list](../.gitbook/assets/StatusOrder_002.jpg)

3. Move the statuses that nobody needs to **Hidden statuses**, for example **To be visited**, **Visited** and **Not visited**.

![The Status order with seven statuses, and To be visited, Visited and Not visited in Hidden statuses](../.gitbook/assets/StatusOrder_003.jpg)

### Result

The account status order is applied automatically to every child mission inside your containers. The **BOX**, **CARDBOARD**, **PALLET** and **PARCEL** container types show **Inherited, no setup**.

![The account status order inherited by the child missions of every container type](../.gitbook/assets/StatusOrder_004.jpg)

## Check the status list of your missions

1. Open a mission or a parcel, in any container type.

### Result

Every mission and parcel shows the same status list, whatever its container type, for example a mission in a pallet, a mission in a box and a parcel.

![The same status list for a mission in a pallet, a mission in a box and a parcel](../.gitbook/assets/StatusOrder_005.jpg)

Your users get the same status list in the back office and in the logistics portal.

![The same status list in the back office and in the logistics portal](../.gitbook/assets/StatusOrder_006.jpg)

## Change the status order

1. When the order changes, edit the account **Status order** once.

### Result

The new order applies to every container type at once. There is no container type to revisit.

## Tips

{% hint style="info" %}
**Hide what nobody uses**: Move the statuses that your teams never use to **Hidden statuses**, so that the status lists stay short and clear for everyone.
{% endhint %}

{% hint style="info" %}
**One change, everywhere**: Edit the status order in one place only. The change reaches every child mission, in every container type, in the back office and in the logistics portal.
{% endhint %}

## Related topics

* [Manage Container Types](README.md)
* [Edit a Container Type](edit-a-container-type.md)
* [Container child missions](container-child-missions.md)
* [Winter Release 2027](../winter-release-2027/winter-release-2027.md)
