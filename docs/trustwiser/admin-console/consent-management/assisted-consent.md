---
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: false
  pagination:
    visible: true
  metadata:
    visible: false
  tags:
    visible: true
  actions:
    visible: false
  anchors:
    visible: true
---

# Assisted Consent

Use **Assisted Consent** to manage a customer's consent preferences on their behalf. This feature is designed for customer support representatives, branch staff, and call center agents who assist customers with granting, updating, or revoking consent.

The guided workflow captures customer details, identity verification, the source of the request, consent changes, and supporting evidence. This helps organizations maintain transparency, accountability, and an audit trail of consent-related activities.

To access, go to **Consent Management** > **Assisted Consent**.

To assist a customer's consent, follow these steps:

{% stepper %}
{% step %}
**Find the customer**

* In the **FIND CUSTOMER** panel, find the customer using any of these—customer ID, mobile number, or email address.
* Then, select **Search custome**r.

TrustWiser fetches the customer and displays it in the right pane.&#x20;

<div align="left" data-with-frame="true"><figure><img src="../../../.gitbook/assets/Assisted Consent -Step1 (Find customer).png" alt="" width="563"><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
**Verify Identity**

Select **Begin session** to verify the customer's identity.

Review the customer's stored information, such as name, mobile number, date of birth, address, and identification details.

Switch between **Card View** and **Table View** to review the information.

<div align="left" data-with-frame="true"><figure><img src="../../../.gitbook/assets/Assisted Consent -Step2 (Verify Identity).png" alt="" width="563"><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
**Modify consent preferences**

The **Consent Preferences** section provides three tabs:

* **Consent Categories:** Manage consent for specific purposes or categories of data processing.
* **Channels:** Manage consent for communication channels.
* **Sharing Partners:** Manage consent for sharing data with third parties.

Navigate across the tabs and toggle the permission ON or OFF to grant or revoke consent as per the customer's request.&#x20;

Review the **Current** and **Proposed** statuses to verify the changes.

<div align="left" data-with-frame="true"><figure><img src="../../../.gitbook/assets/Assisted Consent -Step3 (Update Preferences).png" alt=""><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
**Upload Evidence and Apply changes**

After updating the consent preferences, upload the supporting evidence to record how the customer had raised the request to modify the consent preferences. This helps maintain traceability for internal reviews, audits, and customer-related investigations.

To upload,&#x20;

* Select the **Proof Type**.
* Select the **Reason for change.**
* Enter a **summary** of the requested changes.
* Enter the customer instructions in the **Evidence description**.
* Select **Choose File** and attach the supporting document.

Then, select **Upload Supporting Evidence**.

<div align="left" data-with-frame="true"><figure><img src="../../../.gitbook/assets/Assisted Consent -Step3 (Update Preferences) (1).png" alt="" width="563"><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
**Review and apply changes**

Confirm that the following compliance checkpoints are marked complete:

* **Session Context Recorded**
* **Consent Changes Selected**
* **Supporting Evidence Uploaded**

Review the changes and select **Apply Changes to Customer Account**.

<div align="left" data-with-frame="true"><figure><img src="../../../.gitbook/assets/Assisted Consent -Step4 (Evidance &#x26; Review)).png" alt="" width="563"><figcaption></figcaption></figure></div>

The updates are applied to the customer's account, and the session is recorded in the organization's audit trail.
{% endstep %}
{% endstepper %}
