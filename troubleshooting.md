---
icon: wrench
cover: .gitbook/assets/Troubleshooting.webp
coverY: 0
layout:
  width: default
  cover:
    visible: true
    size: hero
    mask: none
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Troubleshooting

{% hint style="info" %}
Can't find your issue here? Please open a new issue on [GitHub](https://github.com/MEDomicsLab/MEDiml-app/issues).
{% endhint %}

<details>

<summary>How to read the settings page</summary>

The **Settings** page is the central diagnostic page of the application. Whenever MEDiml is not behaving as expected, this should be the first place you visit.

<figure><img src=".gitbook/assets/SettingsPage.webp" alt=""><figcaption><p>MEDiml's settings page</p></figcaption></figure>

</details>

<details>

<summary>Red Dot on the Settings Icon</summary>



A **red dot** displayed on the Settings icon indicates that one or more critical services or requirements are not configured correctly.

<figure><img src=".gitbook/assets/image (16).png" alt=""><figcaption><p>Settings icon red dotted</p></figcaption></figure>

When this occurs:

1. Open the **Settings** page.
2. Review all status indicators.
3. Resolve any warnings or errors before continuing.

</details>

<details>

<summary>Go Server</summary>

{% hint style="info" %}
**Expected Status:** ✅ **Running**
{% endhint %}

The **Go Server** is responsible for communication between the graphical interface and the MEDiml backend.

**If the Server Is Not Running:**

1. Open the **Settings** page.
2. Click **Start Server**.
3. Wait until the status changes to **Running**.

<figure><img src=".gitbook/assets/HowToStartGo.webp" alt=""><figcaption><p>How to start the Go server</p></figcaption></figure>

If the server does not start:

* Wait at least **60 seconds**.
* Click **Start Server** again.
* Repeat the process a few times if necessary.

</details>

<details>

<summary>Python Environment Path</summary>

The **Python Environment Path** setting must never be empty.

{% hint style="info" %}
**Expected Value:** The path should point to the bundled Python environment located inside the .mediml folder created during installation.
{% endhint %}

**Common Symptoms**

* Extraction jobs fail immediately.
* Learning pipelines do not start.
* Package installation errors appear.

**Resolution**

If the path is empty or invalid:

1. Open the **Settings** page.
2. Launch the **First Setup** wizard (see below).
3. Reinstall or reconfigure the bundled environment.

</details>

<details>

<summary>MongoDB Server</summary>

MEDiml uses MongoDB for internal data management.

{% hint style="info" %}
Expected Status: ✅ Running
{% endhint %}

**If MongoDB Is Not Running**

1. Open the **Settings** page.
2. Click **Restart Server**.
3. Wait for the status to change to **Running**.

If needed:

* Wait at least **60 seconds** between attempts.
* Retry several times.

</details>

<details>

<summary>First Setup Modal</summary>

The **Show First Setup Modal** option can be used at any time to rerun the initial installation procedure.

**Use the First Setup Wizard If:**

* Python installation failed.
* MongoDB installation failed.
* Python or MongoDB was accidentally deleted.
* A system update damaged the installation.
* The bundled environment is missing.
* You are unsure whether the installation completed successfully.

<figure><img src=".gitbook/assets/FirstModal.webp" alt=""><figcaption><p>MEDiml's first setup wizard</p></figcaption></figure>

Running the wizard will reinstall and reconfigure the required components.

</details>

<details>

<summary>Python Bundled Status</summary>

{% hint style="info" %}
Expected Status: ✅ Yes
{% endhint %}

**If the Status Is "No"**

The bundled Python installation is missing or could not be detected.

**Resolution**

Launch the **First Setup Wizard** and reinstall the bundled environment.

</details>

<details>

<summary>Required Packages</summary>

MEDiml depends on several Python packages to perform feature extraction, machine learning, and data processing.

{% hint style="info" %}
Expected Status: ✅ All requirements are met
{% endhint %}

**If Packages Are Missing**

1. Open the **Settings** page.
2. Locate the **Required Packages** section.
3. Click **Install**.
4. Wait for the installation to complete.

<figure><img src=".gitbook/assets/MissingPackages.webp" alt=""><figcaption><p>How to ensure all python packages are installed</p></figcaption></figure>

The status should return to: **All requirements are met** before running any workflows.

</details>

<details>

<summary>Viewing Developer Logs</summary>

When troubleshooting a problem, additional information can be obtained through the developer tools.

**Open Developer Tools**

1. Click **Help** in the application's top menu bar.
2. Select **Toggle Developer Tools**.
3. Open the **Console** tab.

<figure><img src=".gitbook/assets/DeveloperTools.webp" alt=""><figcaption><p>How to check the logs' console</p></figcaption></figure>

**Why This Helps**

The console displays:

* Application errors
* Backend communication errors
* Python execution errors
* Package installation failures
* Startup and initialization issues

Sharing these messages with the MEDiml team can significantly speed up issue diagnosis and resolution.

</details>

<details>

<summary>The application froze</summary>

Occasionally, the graphical interface may stop responding.

**Force Reload the Application**

1. Click **Help** in the top menu bar.
2. Select **Force Reload**.

<figure><img src=".gitbook/assets/FroceReload.webp" alt="" width="375"><figcaption><p>How to force reload MEDiml</p></figcaption></figure>

This reloads the interface without requiring a full application restart and often resolves temporary UI issues.

</details>

***

### Still Experiencing Issues?

If you are still facing problems, please check the [issue tracker](https://github.com/MEDomicsLab/MEDiml-app/issues) for similar bugs; if none are found, [open a new issue](https://github.com/MEDomicsLab/MEDiml-app/issues/new/choose) and provide any logs available in the developer console. The more details you provide, the faster the issue can be diagnosed and resolved.
