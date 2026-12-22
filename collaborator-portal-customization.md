# Collaborator Portal Customization

Every team works differently. With **Display & navigation**, an account administrator can shape the collaborator portal to fit the way their team works: the order of the modules, the modules that are hidden, the page that users land on after signing in, the Home quick actions, the layout of the shipment form, the colours and the logos. Everything lives in one place, and your changes are stored as soon as you save them, with no deployment and nothing to ask Nomadia for.

## Before you begin

* Sign in to **Nomadia Delivery** as an account administrator with access to **Configuration**.
* Keep in mind that these settings apply to every user and sub-user of the account.
* If you already set up the order and visibility of the tabs on the **Header tab order** page, nothing needs to be migrated: your module order and visibility carry over automatically. See [Customize Navigation Tabs](customize-navigation-tabs.md).

## Feature overview

* **Modules**: The list of the header modules, such as **Home**, **Shipments**, **Returns**, **Simulation** and **Dashboard**, with their order, the **Start page** and their **Visibility** (**Visible** or **Hidden**). The counter at the top shows how many modules are visible, for example **11 of 11 visible**.
* **Home page quick actions**: The **Create a shipment** and **Create a delivery point** buttons shown on Home to users who have the matching right.
* **Home creation buttons**: Buttons shown on Home to create a shipment from a configuration, for all profiles or only for some.
* **Shipment form columns**: The number of columns in which the shipment creator and editor lay out their fields: **2 columns**, **3 columns** or **4 columns**.
* **Skip the first page of the shipment creator**: Opens the shipment creator straight on its second page.
* **Colours**: The **Portal background**, the background of the **Read-only fields** and the **Primary colour**, chosen from presets or as a **Custom colour**. Contrast checks keep the text readable.
* **Logos**: Your own **Wide logo** and **Small square logo**, instead of the Nomadia logos.
* **Preview**: Sample content that shows your changes before you save them.
* **Reset to default** and **Save**: The buttons at the bottom of the page.

## Open the Display & navigation page

1. Go to **Configuration**. In the **Web & mobile interface** section, click **Display & navigation**.

![The Web & mobile interface section of Configuration, with Display & navigation](.gitbook/assets/PortalCustom_001.jpg)

The page opens with the list of modules, followed by the Home, shipment form, colour and logo settings.

## Reorder and hide the modules

1. Drag a module by its handle to its new position. You can also click a row and press **Alt + ↑** or **Alt + ↓**.
2. Under **Visibility**, click **Hidden** for each module that your teams don't need. To show it again, click **Visible**.

![The list of modules with their start page and their visibility](.gitbook/assets/PortalCustom_002.jpg)

{% hint style="info" %}
The start page can't be hidden: pick another start page first. The **Configuration** tab can't be hidden either, because it holds this screen.
{% endhint %}

## Choose the start page

1. Under **Start page**, click the button of the module where users land when they sign in, for example **Home**.

## Set the Home actions and the shipment form

1. Under **Home page quick actions**, select or clear **Create a shipment** and **Create a delivery point**.
2. Under **Home creation buttons**, click **Pick a configuration**, choose a configuration, and then click **+**. In the profiles list next to the button, choose the profiles that see it. Leave the profiles empty to show the button to everyone. To remove a button, click the trash icon.
3. Under **Shipment form columns**, click **2 columns**, **3 columns** or **4 columns**.
4. Optionally, switch on **Skip the first page of the shipment creator**. The first page still shows when it has something to choose, such as the branch or the shipment type.

![The Home page quick actions, the Home creation buttons and the Shipment form columns](.gitbook/assets/PortalCustom_003.jpg)

## Set the colours

1. Under **Colours**, choose the **Portal background**, for example **Soft blue**. The side menu keeps its own colour.
2. Choose the background of the **Read-only fields**, for example **Yellow**, so that they stand out from the white editable fields.
3. Choose the **Primary colour** of the buttons, the side menu and the accents, or click **Custom colour** to pick any colour.
4. Check the contrast results under each colour, for example **Pass: text contrast 13.3:1**.

![The Colours section with the Portal background and the Read-only fields presets](.gitbook/assets/PortalCustom_004.jpg)

## Add your logos

1. Under **Logos**, click **Upload** under **Wide logo**, and choose your logo for the menu header when the menu is expanded. Use a PNG, JPEG or SVG file of at most 1 MB, wider than tall.
2. Click **Upload** under **Small square logo**, and choose your square logo for the collapsed menu.
3. To go back to the Nomadia logo, click **Remove**. A slot with no logo of yours keeps its default logo.

![The Logos section with the Wide logo and the Small square logo](.gitbook/assets/PortalCustom_005.jpg)

## Preview and save your changes

1. Under **Preview**, check the sample content: it shows your modules, colours, logos and read-only fields before you save them.
2. Click **Save**. To restore the default settings, click **Reset to default**.

![The Preview section with sample content](.gitbook/assets/PortalCustom_006.jpg)

![Illustration of the preview with a custom logo, a green primary colour and yellow read-only fields](.gitbook/assets/PortalCustom_007.jpg)

### Result

**Saved** appears at the bottom of the page. Your settings are stored straight away, with no deployment. At their next sign-in, your users get the new menu and land on the page you chose. If you set up the tabs before this release, your module order and visibility carry over automatically, with nothing to migrate.

![Illustration of a module order and a hidden module carried over from before the release](.gitbook/assets/PortalCustom_008.jpg)

## Tips

{% hint style="info" %}
**Preview before you save**: Try several colours and logos and check the **Preview** each time. Nothing changes for your users until you click **Save**.
{% endhint %}

{% hint style="info" %}
**Keep the text readable**: Pick colours that show **Pass** in the contrast checks, so that every user can read the portal easily.
{% endhint %}

## Related topics

* [Customize Navigation Tabs](customize-navigation-tabs.md)
* [Keyboard Shortcuts Configuration](keyboard-shortcuts-configuration.md)
* [Home Page](readme-1/README.md)
* [Winter Release 2027](winter-release-2027/winter-release-2027.md)
