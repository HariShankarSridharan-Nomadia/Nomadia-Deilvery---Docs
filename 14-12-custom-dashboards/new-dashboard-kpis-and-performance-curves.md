# New Dashboard KPIs and Performance Curves

The dashboard gives supervisors richer and more accurate insights into their missions. Six new mission KPIs join the indicator catalog, performance curves can be split into one curve for each user, branch, sector or shipper, missions with several steps are counted once, and filters cascade reliably between connected widgets.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that can view and edit dashboards.
* Open the **Dashboard** tab, and select the dashboard that you want to change, for example **Mission status**. See [Custom Dashboards](README.md).

## Feature overview

* **Mission status dashboard**: Supervisors follow their missions with counters such as **Missions delivered**, **Missions loaded** and **Missions in distress**.
* **Six new mission KPIs**: Six new mission indicators join the **Add an indicator** catalog, so that you can show more of the metrics that matter to you. Each indicator that you add becomes a widget, just like the others.
* **Segmented curves**: With **Segment by**, a curve shows one line for each **Users**, **Branches**, **Sectors** or **Shippers** item, instead of only the account total. The 10 largest items get their own curve, and the rest are grouped under **Others**.
* **Time slot**: A curve can show the **Whole day**, the **Morning**, the **Afternoon**, or compare **Morning vs afternoon**.
* **Exact counts for multi-step missions**: A mission with several steps, such as a pickup and a delivery, is counted once instead of twice, so that your totals are accurate.
* **Cascading filters**: The **Filters** of the dashboard apply across the connected widgets, so that every figure stays consistent when you drill down from one widget to the next.

![The Mission status dashboard with the Missions delivered, Missions loaded and Missions in distress counters](../.gitbook/assets/DashboardKPIs_001.jpg)

## Add a new KPI to the dashboard

1. On the dashboard, click **Edit**.
2. Click **Add an indicator**. The **Add an indicator** panel opens with the catalog of indicators.
3. Find the indicator: type its name in **Search for an indicator**, or click a category, such as **Shipments**, **Fulfillment**, **Shipment type**, **Consumption**, **Administration** or **Others**.
4. Click **+** next to the indicator. **Added** appears next to the indicators that are already on the dashboard.
5. Click **Save**. To leave without saving, click **Cancel**.

![The Add an indicator panel with the search box, the categories and the Shipments indicators](../.gitbook/assets/DashboardKPIs_002.jpg)

### Result

The indicator appears on the dashboard as a counter, just like the other widgets. You can resize it, move it and change its settings.

## Split a curve by user, branch, sector or shipper

1. On the dashboard, click **Edit**.
2. Click the settings icon of the widget, for example **Missions delivered**. The **Widget settings** panel opens.
3. Under **Representation**, click **Line chart**.
4. Under **Segment by**, click **Users**, **Branches**, **Sectors** or **Shippers**. To show only the account total, click **None**.
5. Optionally, under **Time slot**, click **Whole day**, **Morning**, **Afternoon** or **Morning vs afternoon**.
6. Click **Save**.

![The Widget settings panel with Line chart, Segment by Users and Time slot Whole day selected](../.gitbook/assets/DashboardKPIs_003.jpg)

### Result

The widget shows one curve for each item, next to the total, so that you can compare how each entity contributes instead of seeing only the account total.

![Illustration of the Missions delivered curve split into one line for each entity, next to the total](../.gitbook/assets/DashboardKPIs_005.jpg)

![Illustration of the contribution of each deliverer compared with the account total](../.gitbook/assets/DashboardKPIs_006.jpg)

## Check the counts of multi-step missions

You don't need to change anything. A mission with several steps, for example **Step 1 · Pick-up** and **Step 2 · Delivery**, is now counted once in the dashboard KPIs, instead of once for each step.

![Illustration of a multi-step mission counted twice before and counted once now](../.gitbook/assets/DashboardKPIs_007.jpg)

### Result

The totals of your dashboard match the real number of missions.

## Filter the whole dashboard

1. On the dashboard, click **Filters**. The **Filters** panel opens.
2. Choose the values in **Branches**, **Users**, **Shippers** and **Carriers**. To filter on a custom field, under **Custom fields**, click **Add a criterion**.
3. Click **Apply**. To clear the filters, click **Reset**.

![The Filters panel of the dashboard with Branches, Users, Shippers, Carriers and Custom fields](../.gitbook/assets/DashboardKPIs_004.jpg)

### Result

The filters cascade to the connected widgets. When you drill down from one widget to the next, the totals stay the same at every step. Your filters and your period are kept for your next visit.

![Illustration of a drill-down from widget 1 to widget 3, with the same totals at every step](../.gitbook/assets/DashboardKPIs_008.jpg)

## Tips

{% hint style="info" %}
**Find a KPI quickly**: In the **Add an indicator** panel, type part of the name in **Search for an indicator** instead of scrolling through the whole catalog.
{% endhint %}

{% hint style="info" %}
**Keep segmented curves readable**: A segmented curve shows the 10 largest items and groups the rest under **Others**. Combine **Segment by** with the dashboard **Filters**, for example one branch, to focus on the entities that you want to compare.
{% endhint %}

## Related topics

* [Custom Dashboards](README.md)
* [Configure the Display of my KPI](../readme-1/configure-the-display-of-my-kpi.md)
* [Winter Release 2027](../winter-release-2027/winter-release-2027.md)
