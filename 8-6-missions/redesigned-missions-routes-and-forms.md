# Redesigned Missions, Routes and Forms

The Missions, Routes and Forms screens have been redesigned on the new Nomadia design system. Back-office users get one consistent design across their most used screens: the Mission list, the Actions menu, the Routes tile with its Gantt, list, calendar and single-route views, the mission creator and the mission editor. The redesign applies to every account, with nothing to switch on.

## Before you begin

* Sign in to **Nomadia Delivery** with a back-office user profile that has access to the **Missions** page.
* Nothing needs to be enabled: the new screens are available in every account.

## Feature overview

* **Mission list**: The Mission table runs on the new table component. Filters and status colours work as before, and selecting a mission enables the bulk actions.
* **Actions menu**: Every action is grouped in one menu, with a search box, pins, and the **Customize the list** and **Coloring** options.
* **Routes tile**: Fully rebuilt, with four views: **Gantt**, **list**, **calendar** (day or week) and **single route**.
* **Mission creator and mission editor**: Both use design system controls for their fields, buttons and dialogs. They share one validation engine, so a field added once appears in both.

![The Missions page with one mission selected, the bulk actions enabled, and the Routes tile in Gantt view below](../.gitbook/assets/RedesignedScreens_001.jpg)

## Work with the Mission list and the Actions menu

1. On the **Missions** page, filter the Mission table as usual. The status colours show the state of each mission.
2. Select one or more missions. The **Actions** button shows the number of selected missions, and the pinned actions such as **Assign**, **Unassign**, **Reassign missions**, **Optimize**, **Export** and **Bulk edit** become available.
3. Click **Actions** to open the Actions menu. The actions are grouped by purpose: **Optimize**, **Assign**, **Urgent**, **Create & Edit**, **Grouping & Parcels**, **Documents & Data** and **Custom actions**.
4. To find an action, type in **Search an action**. To show an action as a button in the toolbar, click its pin. To remove all the pins, click **Unpin all**.
5. To change the columns or the colours of the list, click **Customize the list** or **Coloring** at the bottom of the menu.

![The Actions menu with 6 pinned actions, the Search an action box, the action groups, and Customize the list, Coloring and Delete at the bottom](../.gitbook/assets/RedesignedScreens_002.jpg)

### Result

Every action is one click away from the Mission list. For more about pins, see [Quick Action Toolbar](understanding-the-missions-page/quick-action-toolbar.md).

## Switch the views of the Routes tile

The Routes tile is below the Mission list. Use the icons in its toolbar to switch views.

1. **Gantt view**: Every route sits on a timeline, with its deliverer, its date and its stops. This is the view shown under the Mission list above.
2. **List view**: Click the list icon to compare routes in a table, with their **Status**, **Route date**, **Capacity risk**, for example **Within capacity**, and **Filling rate (actual)**, route by route.

   ![The Routes tile in list view with the Status, Route, Route date, Capacity risk and Filling rate (actual) columns](../.gitbook/assets/RedesignedScreens_003.jpg)

3. **Calendar view**: Click the calendar icon, and then click **Day** to see a single day, or **Week** to see the whole week at a glance. Use the arrows and the date box to move to another day or week.

   ![The Routes tile in calendar view, Week, with the departure and the stops of each day for the deliverer](../.gitbook/assets/RedesignedScreens_004.jpg)

4. **Single-route view**: In the Gantt view, double-click a route, for example **DC North AM**, to follow its stops: the route on its timeline and a table of events with their **Status**, **Duration**, **Start time**, **End time** and **Drive duration**. Use the arrows next to the route name to move to the previous or next route, and click **Back** to return to all the routes.

   ![The single-route view of DC North AM with its timeline, the Back and Customize the list buttons, and the table of events](../.gitbook/assets/RedesignedScreens_005.jpg)

### Result

You switch between the overview of all your routes, the comparison of their capacity and filling rates, the calendar, and the detail of one route, in the same tile.

## Create a mission with the mission creator

1. In the **Actions** menu, under **Create & Edit**, click **Add**. The **Add a new mission** page opens.
2. In the first step, choose the **Contractor identifier**, the **Subcontractor**, the **Mission type** and the **Agency**, and then click **Next**.

   ![The first step of Add a new mission with the Contractor identifier, Subcontractor, Mission type and Agency fields, and the Previous, Next, Add and Add and print buttons](../.gitbook/assets/RedesignedScreens_006.jpg)

3. Fill in the mission form. Its sections, such as **Mission Information**, **Container** and **Pickup point**, depend on the configuration selected at the top right, for example **Allfields**.
4. Click **Add**, or **Add and print** to also print the mission documents. Use **Previous** to go back to the first step.

   ![The mission form of Add a new mission with the Mission Information, Container and Pickup point sections](../.gitbook/assets/RedesignedScreens_007.jpg)

### Result

The mission is created. If you click the back arrow before adding it, the **Back to the list** dialog asks you to confirm that you want to leave the page without saving your changes: click **Yes** to leave, or **No** to stay.

![The Back to the list dialog: Do you really want to leave this page without saving your changes? with the Yes and No buttons](../.gitbook/assets/RedesignedScreens_008.jpg)

## Edit a mission with the mission editor

1. In the Mission table, click the pencil icon of a mission. The mission editor opens, with the mission barcode at the top.
2. Use the tabs on the left to move between the parts of the mission: **Mission**, **Items**, **Opening window**, **PoD (Photos)**, **PoD (Sign)**, **Docs**, **Ticket**, **Scan Logs** and **Changes**.
3. Change the fields that you need, and then save your changes.

![The mission editor with the mission barcode, the tabs on the left and the Mission Information section](../.gitbook/assets/RedesignedScreens_009.jpg)

### Result

The mission editor matches the mission creator, tabs and all. For the history of the changes, see [Mission Change History](mission-change-history.md).

## Tips

{% hint style="info" %}
**Pin your daily actions**: Pin the actions that you use every day in the Actions menu, so that they appear as buttons in the toolbar of the Mission list.
{% endhint %}

{% hint style="info" %}
**Pick the right Routes view**: Use the Gantt view to plan the day, the list view to check capacity and filling rates, the calendar to see the week of each deliverer, and the single-route view to follow the stops of one route.
{% endhint %}

## Related topics

* [Missions](README.md)
* [Understanding the Missions Page](understanding-the-missions-page/README.md)
* [Quick Action Toolbar](understanding-the-missions-page/quick-action-toolbar.md)
* [Mission Change History](mission-change-history.md)
* [Workspace Layouts](workspace-layouts.md)
* [Winter Release 2027](../winter-release-2027/winter-release-2027.md)
