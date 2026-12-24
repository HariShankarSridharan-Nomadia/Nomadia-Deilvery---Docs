# Customer Experience Pages

Customer experience pages let your customers follow every delivery online, and you design those pages yourself in Nomadia Delivery. A configuration covers the whole customer journey: before the delivery, scheduling, the upcoming arrival, after the delivery and cancellations. You choose the blocks of each page, your colours, logo and typeface, add translations, preview the pages on mobile or desktop, and publish your changes with no code and no support ticket.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that has access to **Configuration**.
* Have your logo ready, and your brand colours, for example as hex codes.

## Feature overview

* **Configurations**: The **DEFAULT** configuration covers every contractor without their own configuration. You can create a configuration branded for one contractor.
* **Journey steps**: **Global & branding**, **Before the delivery**, **Schedule a delivery**, **Upcoming arrival**, **After the delivery**, **Canceled delivery** and **Planning & slots**.
* **Blocks, Settings and General**: **Blocks** lists the blocks of a page from top to bottom, **Settings** edits the selected block, and **General** sets the colours, typeface and corner radius for every block on every journey step.
* **Preview**: Preview each page on **Mobile** or **Desktop**, and in another language with **Preview in**, such as French, German, Spanish, Portuguese, Italian or Dutch.
* **Publish**: Your changes go live when you click **Publish**.

![The Customer experience pages (new) list with the DEFAULT configuration for all contractors without their own](../.gitbook/assets/CustomerExperiencePages_001.jpg)

## Open a configuration

1. Go to **Configuration** > **Alerts & notifications** > **Customer experience pages (new)**.
2. Click the pencil icon of a configuration, for example **DEFAULT**. The editor opens on **Global & branding**.

![The editor of the DEFAULT configuration with the journey steps, the mobile preview and the Blocks tab listing Header & logo, Image banner, Rich text, Contact button, FAQ accordion and Footer](../.gitbook/assets/CustomerExperiencePages_002.jpg)

### Result

The left panel lists the journey steps, the middle shows a preview of the page, and the right panel shows the **Blocks**, **Settings** and **General** tabs.

## Set the global look and branding

**Global & branding** sets the header, the footer and the look that every page shares.

1. On the **Blocks** tab, switch the blocks on or off. Their position is set automatically. To insert extra text after a block, click **Add custom text**.
2. To edit a block, select it in the preview. For example, select the header: the **Settings** tab shows **Header & logo**, where you set the **Vertical spacing**, the **Logo** and the **Header text**. Click **Translations** to add the header text in other languages. To hide the block, click **Remove this block**.

   ![The Settings tab of the Header & logo block with Vertical spacing, Logo, Header text, Translations and Remove this block](../.gitbook/assets/CustomerExperiencePages_003.jpg)

3. On the **General** tab, choose the **Primary / actions** colour, the **Header & footer background**, the **Page background**, the **Typeface** and the **Corner radius**. Pick a suggested colour or type a hex code.

![The General tab with the Primary / actions, Header & footer background and Page background colours, the Typeface Roboto (Nomadia default) and the Corner radius](../.gitbook/assets/CustomerExperiencePages_004.jpg)

### Result

The preview shows your branding at once, on every journey step.

## Review each journey step

1. Click a journey step to see its page:
   * **Before the delivery**: the time window announcement, 1 to 3 days ahead, with the status timeline, the arrival window and the delivery details.
   * **Schedule a delivery**: the self-booking page and booking portal, where customers book a slot.
   * **Upcoming arrival**: live tracking on the delivery day, which shows how close the driver is.
   * **After the delivery**: the proof of delivery, with the signature and documents, and feedback.
   * **Canceled delivery**: what the customer sees after a cancellation, with a way to get in touch.
   * **Planning & slots**: the worked days and bookable time slots of the booking portal.
2. Use **Mobile** and **Desktop** to check the page on both screens, and **Preview in** to check it in another language.

![The Before the delivery step with the status timeline, the arrival window 14:20 – 14:50 and the delivery details](../.gitbook/assets/CustomerExperiencePages_005.jpg)

![The Upcoming arrival step with the status timeline, the arrival window and the live map](../.gitbook/assets/CustomerExperiencePages_006.jpg)

### Result

You see every page that your customers see, from the order to the delivery or the cancellation. A red dot next to a journey step, such as **Planning & slots**, means that a setting needs your attention.

## Publish your changes

1. When you're ready, click **Publish** at the top right.
2. To undo your last changes before publishing, click the undo arrow next to **Published**.

### Result

Your changes go live on the customer experience pages, with no code and no support ticket.

## Create a configuration for a contractor's own brand

1. In the **Customer experience pages (new)** list, click **Actions**, and then click **Create configuration**.
2. Type an **Identifier**, for example **ACME_TRACKING**.
3. Under **Is this configuration for a contractor?**, choose **Yes** (branded for one contractor), and then pick the **Contractor**. Contractors that already have a configuration are not listed. Choose **No** for a configuration for the transporter.
4. Click **Create configuration**, or **Cancel** to leave without creating it.

![The Create configuration dialog with the identifier ACME_TRACKING, Yes Branded for one contractor, and the contractor APIContractor](../.gitbook/assets/CustomerExperiencePages_007.jpg)

### Result

The new configuration appears in the list. Design and publish it the same way as **DEFAULT**. Contractors without their own configuration keep using **DEFAULT**.

## Tips

{% hint style="info" %}
**Start with Global & branding**: Set your logo, colours and typeface first, so that every journey step shares the same look before you review each page.
{% endhint %}

{% hint style="info" %}
**Check every language**: Use **Preview in** to check the pages in each language that your customers use, and add translations for your own wording.
{% endhint %}

## Related topics

* [Booking Portal](README.md)
* [Configure the Portal](booking-slots/configure-the-portal.md)
* [Automated Slot Booking Reminders](automated-slot-booking-reminders.md)
* [Winter Release 2027](../winter-release-2027/winter-release-2027.md)
