# AI Document Template Import

AI document template import lets administrators and integrators turn a document that they already have into a new document template, in minutes instead of hours. You upload a branded PDF or Word document, the AI reads its layout and content and proposes which template variable fits each field, you check the proposals, and you get a draft that keeps the look of your document. You then fine-tune the draft in the template editor.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that has access to **Configuration**.
* Have the document that you want to reuse, as a **PDF** or **DOCX** file, for example your branded delivery note.

## Feature overview

* **Three ways to start**: When you create a template, you can **Build it in the editor**, **Upload an existing document**, or **Start from an existing template**.
* **Three agents**: When you upload a document, **Document Reader** extracts its text and layout, **Parameter Matcher** maps what it finds to your parameters, and **Template Generator** assembles the template.
* **Wizard steps**: **Source document**, **Analysis**, **Review mapping**, **Draft** and **Save**. Nothing is saved until the last step.
* **Advanced analysis**: An option where the AI maps every field itself. It is slower, and it can match labels that the normal analysis misses.
* **Template editor**: You fine-tune the draft with fields, text, tables and images, preview it as a PDF, and view the template as JSON.

![The Document templates page under Documents & surveys, with the New template button](../.gitbook/assets/AIDocTemplate_001.jpg)

## Upload your document

1. Go to **Configuration** > **Documents & surveys** > **Document templates**.
2. Click **New template**. The **Create a document template** page opens.
3. Under **Upload an existing document**, click **Upload a document**.

   ![The Create a document template page with the template types and the Build it in the editor and Upload an existing document options](../.gitbook/assets/AIDocTemplate_002.jpg)

4. Under **Template type**, choose what the template is used for, for example **Visit report template** or **Consignment note template**.
5. To let the AI map every field itself, turn on **Advanced analysis**.
6. Drop your PDF or DOCX file in the box, or click **Drop the file here, or click to browse** and select it.

![The Import your branded document step, with the template type, the Advanced analysis option and the box to drop a PDF or DOCX file](../.gitbook/assets/AIDocTemplate_003.jpg)

{% hint style="info" %}
The multi-temperature consignment note can't be analysed from a document. It stays available when you build the template in the editor.
{% endhint %}

### Result

The **Analysis** step starts: the AI reads the layout and the content of your document.

## Review the proposed field matching

The images in this section are illustrations with sample data, not real app screens.

1. In the **Review mapping** step, check each proposal: for each field found in your document, for example **Mission number** or **Recipient phone**, the AI proposes a template variable, for example **Mission / Number** or **Mission / Consignee / Phone**.
2. If a proposal is wrong, open its list and choose the right variable. For example, if **Recipient phone** is matched to **Mission / Sender / Phone**, change it to **Mission / Consignee / Phone**.
3. When every proposal is right, click **Apply to draft**.

![Illustration with sample data: a delivery note on the left and the proposed field matching on the right, applied to the draft](../.gitbook/assets/AIDocTemplate_004.jpg)

### Result

The **Draft** step shows the template draft next to your original document. The draft keeps the look of your document, including its logo, images and tables, with the matched fields replaced by template variables.

![Illustration with sample data: the original document and the template draft with its variables, Logo, Images and Tables kept](../.gitbook/assets/AIDocTemplate_005.jpg)

## Fine-tune the draft in the template editor

1. In the template editor, add components from the **Components** panel: drag them onto the page, or click them to add them. The components are **Field**, **Text**, **Divider**, **Image**, **Table**, **Grid**, **Page number** and **Group**.
2. Click an element on the page to edit it. Drag an element to move it, or drag its handles to resize it.
3. To check the result, click **Preview PDF**. To add a page, click **Add page**.
4. To see the template as JSON, click **View JSON**, and then click **Close** to keep editing.
5. Click **Continue**, and then save the template in the **Save** step.

![The template editor with the Components panel, the draft of a visit report template, and the View JSON, Preview PDF and Continue buttons](../.gitbook/assets/AIDocTemplate_006.jpg)

![The View JSON window with the template's page format, header, footer and pages](../.gitbook/assets/AIDocTemplate_007.jpg)

### Result

The new template is saved and appears in the **Document templates** list. To leave the wizard at any time without saving, click **Close**.

## Tips

{% hint style="info" %}
**Check every proposal**: The AI proposes, you decide. Read each matched variable before you click **Apply to draft**, especially for similar fields such as the sender and the recipient.
{% endhint %}

{% hint style="info" %}
**Try Advanced analysis for unusual labels**: If the normal analysis misses fields whose labels are unusual, upload the document again with **Advanced analysis** turned on.
{% endhint %}

## Related topics

* [Manage Document Templates](README.md)
* [Customizing Word Templates](customizing-word-templates.md)
* [Document Support by Mission Type](document-support-by-mission-type.md)
* [Winter Release 2027](../winter-release-2027/winter-release-2027.md)
