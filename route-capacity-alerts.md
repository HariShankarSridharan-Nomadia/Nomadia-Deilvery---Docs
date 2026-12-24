# Route Capacity Alerts

Route capacity alerts help planners check that every vehicle can carry its route, before dispatch. The route table shows a colour-coded capacity risk and the filling rates of each route, by weight and by volume. Administrators set a rule in **Alert threshold management**, and when a route's mission quantities exceed the threshold, an alert lands in the **Alerts** panel with the exact figures. You spot overloads before they leave the depot.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that has access to the **Missions** page.
* To set the alert rule, use a user profile that has access to **Configuration**.
* Make sure that your vehicles have a capacity and that your missions have quantities, such as a weight and a volume.

## Feature overview

* **Capacity risk**: A colour-coded column of the route table: an orange **Near limit**, or a green **Within capacity**.
* **Filling rates**: **Filling rate (actual)** and **Filling rate (planned)** show the load of each route, by weight and by volume, for example 90% on one route and 30% on another.
* **Totals per route**: The **Total Weight** and **Total Volume** columns show the quantities of each route.
* **Exceeding capacity alert**: A rule that triggers when the total mission quantities of a route exceed a percentage of its vehicle capacity, for example 80%, and notifies the user profiles that you choose.
* **Alerts panel**: The triggered alerts, with the route, the percentage reached, and the weight and volume against the capacity.

![The route table in list view with the Capacity risk column: Near limit for OverCapacity and Within capacity for New trip 1](.gitbook/assets/RouteCapacityAlerts_001.jpg)

## Check the capacity of your routes

1. On the **Missions** page, in the routes tile, click the list icon to show the route table.
2. Read the **Capacity risk** column. For example, the **OverCapacity** route shows an orange **Near limit**, and **New trip 1** is green, **Within capacity**.
3. Scroll right to read **Filling rate (actual)** and **Filling rate (planned)**, by weight (Q1) and by volume (Q2). For example, 90% on one route, 30% on the other.

   ![The Filling rate (actual) and Filling rate (planned) columns with 90% for one route and 30% for the other, by weight and by volume](.gitbook/assets/RouteCapacityAlerts_002.jpg)

4. Scroll further right for the totals per route in the **Total Weight** and **Total Volume** columns, for example 900 in weight and volume on one route, and 300 on the next.

![The Total Weight and Total Volume columns with 900 and 300](.gitbook/assets/RouteCapacityAlerts_003.jpg)

### Result

You see at a glance which routes are near their vehicle's limit, before you dispatch them.

## Set the Exceeding capacity alert

1. Go to **Configuration** > **Alerts & notifications** > **Alert threshold management**.
2. In the **Exceeding capacity** alert (category **Driver/Vehicle**), set the **Threshold**, for example **80** %, and the **Condition**, for example **>**. The alert is triggered when the total mission quantities of a route exceed this percentage of its vehicle capacity.
3. In **Target profiles**, choose who is notified, for example **WebUser**.
4. To escalate the alert to the agency, turn on **Agency Escalation**.
5. Save your changes.

![The Exceeding capacity alert with the threshold 80 %, the condition >, the baseline target and the target profile WebUser](.gitbook/assets/RouteCapacityAlerts_004.jpg)

If the alert isn't in the list yet, click **Add alert**, search for **capacity**, select **Exceeding capacity**, and then click **Save**.

![The Create Alert dialog with the search capacity and the Exceeding capacity alert selected](.gitbook/assets/RouteCapacityAlerts_005.jpg)

### Result

The line under the alert sums up the rule, for example: the alert system triggers notification when **Exceeding capacity is > 80%**.

## Read the triggered alerts

1. Click **Alerts** at the top of the page.
2. On the **Untreated alert** tab, find the alerts of type **Exceeding capacity**.
3. Read the **Description**. For example, the alert for the **OverCapacity** route recorded 120% of the vehicle capacity: a weight of 1,200 against a capacity of 1,000.

![The Alerts panel with an Exceeding capacity alert: User2 Smith on OverCapacity has reached 120 % of the vehicle capacity, Weight 1,200 / 1,000, Volume 1,200 / 1,000](.gitbook/assets/RouteCapacityAlerts_006.jpg)

### Result

The alert tells the planner exactly what to fix: which route, by how much, and on which quantity.

## Tips

{% hint style="info" %}
**Set the threshold below 100%**: A threshold such as 80% warns you while there is still time to move missions to another route, before a vehicle is overloaded.
{% endhint %}

{% hint style="info" %}
**Notify the right people**: Choose target profiles for the planners who build the routes, and turn on **Agency Escalation** if the agency must also know.
{% endhint %}

## Related topics

* [Alert Management](alertmanagement.md)
* [Redesigned Missions, Routes and Forms](8-6-missions/redesigned-missions-routes-and-forms.md)
* [Geofence Distance Check and Hourly Congestion](geofence-distance-check-and-hourly-congestion.md)
* [Winter Release 2027](winter-release-2027/winter-release-2027.md)
