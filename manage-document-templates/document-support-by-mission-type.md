# Document Support by Mission Type

Not every document that **Nomadia Delivery** generates includes every mission type. For example, a loading sheet lists only the delivery missions of a route, and a consignment note (eCMR) is not generated for visit missions. Use the matrix on this page to know which mission types each document includes before you print documents for your drivers, or before you build a custom template.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that has access to the **Missions** tab and the **Configuration** tab.
* Know the six mission types: **Delivery**, **Pickup**, **Chained pickup and delivery**, **Cross docking**, **Visit** and **Drop shipping**.
* For the documents of a route, the missions must be assigned to a route. The consignment note (eCMR) also needs a route that is published on the mobile app.

## Feature overview

* **Mission-level documents**: Documents that you generate for one or more missions:
  * **Sticker labels**: From **Missions** > **Actions** > **Generate sticker labels**, from the **Generate sticker labels** button of a mission, or with **Add and print** when you create a mission.
  * **Mission extract**: From the **Download** button of a mission.
* **Route-level documents**: Documents that you generate for a route, from the **Actions** menu of the routes list:
  * **Route sheet**, **Loading sheet** and **Consignment note (eCMR)**.
* **Mobile documents**: The **Visit report**, the **Reception report** and the **Pickup manifest** are produced by actions in the mobile app, such as finishing a visit, receiving parcels or picking up.
* **Used as...**: The column of the **Document templates** page that shows the document type of each template.
* **Mission Type**: A setting of **Sticker templates** only. It lists the mission types for which the sticker template can be used. The other template types don't have this setting.

![The Used as and Mission Type columns of the Document templates page](../.gitbook/assets/DocumentMissionTypes_001.jpg)

## Document and mission type matrix

**Yes**: the document includes missions of this type. **No**: missions of this type are left out of the document. **Not confirmed**: not checked for this mission type.

| Document | Generated from | Delivery | Pickup | Chained pickup and delivery | Cross docking | Visit | Drop shipping |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sticker labels | Missions | Yes | Yes | Yes | Yes | Yes | Yes |
| Mission extract | Missions | Yes | Yes | Yes | Yes | Yes | Yes |
| Route sheet | Routes | Yes | Yes | Not confirmed | Yes | Yes | Not confirmed |
| Loading sheet | Routes | Yes | No | Not confirmed | No | No | Not confirmed |
| Consignment note (eCMR) | Published routes | Yes | Yes | Not confirmed | Yes | No | Not confirmed |
| Visit report | Mobile app | Not confirmed | Not confirmed | Not confirmed | Not confirmed | Not confirmed | Not confirmed |
| Reception report | Mobile app | Not confirmed | Not confirmed | Not confirmed | Not confirmed | Not confirmed | Not confirmed |
| Pickup manifest | Mobile app | Not confirmed | Not confirmed | Not confirmed | Not confirmed | Not confirmed | Not confirmed |

{% hint style="info" %}
**Chained pickup and delivery and drop shipping on routes**: These missions can't be added to a route with **Assign**. You assign them to a driver with **Assign pickup and delivery mission**, so their row on the route documents is not confirmed.
{% endhint %}

## What the matrix means for each document

* **Sticker labels**: Every mission type is supported. The default sticker templates list all six mission types. A custom sticker template is used only for the mission types selected in its **Mission Type** setting.
* **Mission extract**: Every mission type is supported. The extract is named after the mission, for example **mission\_DEL-0042.pdf**.
* **Route sheet**: Lists every mission of the route in visit order, including pickups, visits and cross docking missions.
* **Loading sheet**: Lists only the delivery missions of the route. Pickup, cross docking and visit missions don't appear on the loading sheet.
* **Consignment note (eCMR)**: Generates one consignment note for each delivery, pickup and cross docking mission of the route. Visit missions get no consignment note. The route must be published on the mobile app. Otherwise, the message *The route is not published, it is impossible to generate the ECMR* appears.

## Choose the mission types of a sticker template

1. Go to the **Configuration** tab. Under **Documents**, click **Document templates**.
2. Click the **Edit** icon of a template whose **Used as...** is **Sticker template**.
3. In **Mission Type**, select the mission types that can use this template. Remove the mission types that must not use it.

![The Mission Type setting of a sticker template](../.gitbook/assets/DocumentMissionTypes_002.jpg)

4. Click **Save**.

### Result

When you generate sticker labels, the **Generate sticker labels** window shows the mission types of the selected format under **Mission Type**.

## Tips

{% hint style="info" %}
**Print the right document**: To give a driver the full list of stops, print the route sheet. The loading sheet shows only what to load for the deliveries.
{% endhint %}

{% hint style="warning" %}
**Publish before the eCMR**: Publish the route on the mobile app before you generate the consignment note. When you publish only to test, turn off **Send delivery notices** in the **Publish on mobile app** window.
{% endhint %}

{% hint style="info" %}
**Only sticker templates have a Mission Type**: You can't limit the other template types to some mission types. They include the mission types shown in the matrix.
{% endhint %}

## Related topics

* [Manage Document Templates](README.md)
* [Customizing Word Templates](customizing-word-templates.md)
* [Accessing eCMR](accessing-ecmr.md)
* [QR Codes on Mission Extracts](qr-codes-on-mission-extracts.md)
* [Article Aggregation in Loading Sheets](article-aggregation-in-loading-sheets.md)
* [Drop Shipping Missions](../8-6-missions/drop-shipping-missions.md)
* [Visit – A New Mission Type](../8-6-missions/visit-a-new-mission-type.md)
* [AI Document Template Import](ai-document-template-import.md)
