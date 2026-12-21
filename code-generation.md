---
icon: recycle
cover: .gitbook/assets/CodeGeneration.webp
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

# Code generation

The code generation feature in the learning module allows users to generate Python code for their experiments with a simple click. This feature enables users to make in-depth changes to the experiment code, share it with other computer scientists, and navigate seamlessly between the user interface and the code base.&#x20;

After running one or multiple experiment pipelines, follow the instructions below to generate the code for a given pipeline.

* Open the results panel:

<figure><img src=".gitbook/assets/CodeGeneration1.webp" alt=""><figcaption></figcaption></figure>

* Click the _Generate_ button to select your pipelines for code generation:

<figure><img src=".gitbook/assets/CodeGeneration2.webp" alt=""><figcaption></figcaption></figure>

* Select the pipelines

<figure><img src=".gitbook/assets/CodeGeneration3.webp" alt=""><figcaption></figcaption></figure>

* Click generation:

<figure><img src=".gitbook/assets/CodeGeneration4.webp" alt=""><figcaption></figcaption></figure>

Consequently, a[ _juypter notebook_](https://jupyter.org/) will automatically open with the generated code:

<figure><img src=".gitbook/assets/image.webp" alt=""><figcaption></figcaption></figure>



{% hint style="danger" %}
In most cases, you need to select the appropriate kernel before running the Jupyter notebook. Follow the instructions below to do so.
{% endhint %}

### Selecting the kernel for your generated code

* Click kernel
* Change kernel
* Select: _med\_conda\_env_
* The selected kernel's name must appear on the top right

<figure><img src=".gitbook/assets/JupyterNotebookKernel.webp" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
If the _med\_conda\_env_ kernel is missing from your kernel list.  Follow the instructions below to add it.
{% endhint %}

Add your _med\_conda\_env_ to your kernel's list by running the following two commands:

```
conda activate med_conda_env
python -m ipykernel install --user --name=med_conda_env
```

You should now be able to generate and interact with notebooks for any machine learning experiment of your choice.
