# No Route Mode vs Route Mode

**Nomadia Delivery** works in one of two modes. In **route mode**, you plan, optimize and follow the routes of your deliverers. In **No Route mode**, you manage and trace missions without routes: the features related to route planning are hidden, and you control how each mission moves from one status to the next. Use this page to understand the differences between the two modes and to choose the one that fits your operations.

## Before you begin

* Sign in to **Nomadia Delivery**.
* Check which mode your account uses by looking at the navigation bar. In No Route mode, the navigation bar shows only the essential modules, such as **Home**, **Missions**, **Dashboard** and **Configuration**. In route mode, it also shows modules such as **Simulation** and **Fulfillment**.

## Feature overview

* **Route mode**: For companies that plan delivery rounds. You group missions into routes, assign them to deliverers, optimize them, publish them on the mobile app, and follow them in real time.
* **No Route mode**: For companies that prioritize mission management and traceability over route optimization, for example operations inside buildings or hubs. Missions are not grouped into routes, and the interface hides all features related to route planning.
* **Mission status workflow**: In No Route mode, you define which status a mission can move to, and which user profiles can apply each change.
* **Depots and buildings**: In route mode, a depot is where routes start and end. In No Route mode, buildings are mapped to users, so that each user sees only the locations they work in.

## Compare the two modes

| Area | Route mode | No Route mode |
| --- | --- | --- |
| Main goal | Plan, optimize and follow delivery routes | Manage and trace missions without routes |
| Navigation bar | All modules, including **Simulation** and **Fulfillment** | Essential modules only, such as **Home**, **Missions**, **Dashboard** and **Configuration** |
| Routes | Create routes manually or with the optimization, and view them in the **Gantt view** and the **Route editor** | Not available: missions are not grouped into routes |
| Optimization and simulation | Available in the **Simulation** module | Not available |
| Real-time follow-up of routes | Available in the **Fulfillment** module | Not available |
| Mission tracking | **Missions** page, with the map of the missions | **Missions** page, with the **Maps** and **Details** tabs |
| Mission statuses | Statuses change as the deliverer progresses through the route in the mobile app | You define the allowed status changes and the user profiles that can apply them, in the **Workflow** tab |
| Proximity check | Not part of the status workflow | A **Proximity** option per status change requires the user to be close to the customer address |
| Container status hierarchy | Not available | The status of a parent container follows its child missions, in the order of priority that you set |
| Depots / buildings | Depots are the start and end points of routes | Buildings are mapped to users, with a quick building selector |
| Shuttles | **Shuttle Mission Management** moves missions between sites with shuttle routes | Shuttle names are kept in a custom field and assigned to missions with **Bulk Edit** |
| Route documents | Route sheet, loading sheet and consignment note (eCMR) are generated for each route | Not available, because there are no routes. Mission-level documents, such as sticker labels and mission extracts, remain available |
| Subcontractors | Assign missions and routes to subcontractors | Assign missions to subcontractors, and communicate with them through an integrated iFrame |

## Choose the right mode

### Use route mode when

* Your deliverers drive delivery rounds with several stops.
* You want to optimize the order of the stops, the distance or the working time.
* You need route documents, such as route sheets, loading sheets or consignment notes.
* You follow your deliverers in real time during the day.

### Use No Route mode when

* Your missions are handled inside buildings, hubs or depots, without delivery rounds.
* You need strict control over who changes each mission status, and in which order.
* You want a simple interface that shows only mission management and tracking.

## Tips

{% hint style="info" %}
**Features only in No Route mode**: **Customizing Workflow** and **Customize the Status Hierarchy** are available only for accounts configured in No Route mode.
{% endhint %}

{% hint style="warning" %}
**Missing modules**: If you don't see **Simulation** or **Fulfillment** in the navigation bar, your account is probably configured in No Route mode. These modules are not available in this mode.
{% endhint %}

## Related topics

* [No Route Mode](README.md)
* [Customizing Workflow](customize-work-flow.md)
* [Customize the Status Hierarchy](customizethestatushierarchy.md)
* [Manage the Depots / Buildings](manage-the-depots.md)
* [Manual Route Creation](../../8-6-missions-1/manualroutecreation.md)
* [Simulation](../../simulation/simulation.md)
* [Shuttle Mission Management](../../8-6-missions-1/shuttle-mission-management.md)
* [Document Support by Mission Type](../../manage-document-templates/document-support-by-mission-type.md)
