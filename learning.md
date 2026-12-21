---
description: >-
  Our software provides tools for model training using extracted features and
  facilitates the analysis of machine learning results, with a focus on the
  simplest models possible.
icon: microchip-ai
cover: .gitbook/assets/Learning.webp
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

# Learning

{% hint style="success" %}
A tutorial video is available at the bottom of the page
{% endhint %}

Like feature extraction, the learning module also utilizes a drag-and-drop design, allowing users to define their machine learning pipeline which incorporates feature processing steps such as cleaning, feature selection, and more.

The next sections explain how to use this module to train your models and analyze results.

The following image depicts the available resources in the leaning module interface:

<figure><img src=".gitbook/assets/MEDomicsLabLearningModule.webp" alt=""><figcaption></figcaption></figure>

Having gained an understanding of the various components of the extraction interface, the following section illustrates the available nodes, highlighting their individual functionalities, inputs, and outputs:

| Node                                                                             | Description                                                                                                                                                                                                                                                                                                                                                                                                               | In-Nodes                                                               | Out-Nodes                                                                           |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| <img src=".gitbook/assets/SplitNode (2).webp" alt="" data-size="original">        | Based on the chosen options, this node generates and stores a holdout set for subsequent model evaluation.                                                                                                                                                                                                                                                                                                                | No inputs                                                              | Design                                                                              |
| <img src=".gitbook/assets/DesingNode (1).webp" alt="" data-size="original">       | The design node allows you to configure various options for your machine learning experiment, including the experiment name, data splitting method, train and test portions, and more. Additionally, this node will create a separate folder to store all files related to the experiment.                                                                                                                                | Split                                                                  | Data                                                                                |
| <img src=".gitbook/assets/DataNode-panel.webp" alt="" data-size="original">             | This is employed to specify your feature set. After setting the features folder, you can choose the features file (CSV files) to use in your experiment.                                                                                                                                                                                                                                                                  | Design                                                                 | <p>Cleaning</p><p>Normalization</p><p>Feature Reduction</p><p>Radiomics Learner</p> |
| <img src=".gitbook/assets/CleaningNode.webp" alt="" data-size="original">         | <p>Data cleaning consists of four parts:</p><ul><li><strong>Remove missing features</strong></li><li><strong>Remove missing patients</strong></li><li><strong>Remove invariant features</strong></li><li><strong>Impute missing features</strong></li></ul>                                                                                                                                                               | Data                                                                   | <p>Normalization</p><p>Feature Reduction</p><p>Radiomics Learner</p>                |
| <img src=".gitbook/assets/NormalizationNode.webp" alt="" data-size="original">    | Normalizing radiomics features using ComBat method to mitigate batch effects arising from data from different sources.                                                                                                                                                                                                                                                                                                    | <p>Data</p><p>Cleaning</p>                                             | <p>Feature Reduction</p><p>Radiomics Learner</p>                                    |
| <img src=".gitbook/assets/FSRNode.webp" alt="" data-size="original">              | Feature selection consists of selecting predictive features using the false discovery avoidance method. All the parameters are explained in the method's [paper](https://ieeexplore.ieee.org/document/8528467).                                                                                                                                                                                                           | <p>Data</p><p>Cleaning</p><p>Normalization</p>                         | Radiomics Learner                                                                   |
| <img src=".gitbook/assets/RadiomicsLearnerNode.webp" alt="" data-size="original"> | This node sets all options to the model used. [XGBoost ](https://xgboost.readthedocs.io/en/stable/)is the only algorithm supported for now, and its settings can be tuned using an automatic approach: [PyCaret ](https://pycaret.org/)or using a random or a grid search.                                                                                                                                                | <p>Data</p><p>Cleaning</p><p>Normalization</p><p>Feature Reduction</p> | Analyze                                                                             |
| <img src=".gitbook/assets/AnalyzeNode.webp" alt="" data-size="original">          | The final node is used for analyzing the results obtained from the experiment. You can utilize this node to select specific analysis methods, such as histograms, heatmap, or importance tree. Each method comes with its own set of options that need to be configured. For additional information, please refer to the [documentation ](https://medimage.readthedocs.io/en/latest/tutorials.html)available in _MEDiml_. | Radiomics Learner                                                      | No outputs                                                                          |

### Tutorial video <a href="#tutorial-video" id="tutorial-video"></a>

{% embed url="https://www.youtube.com/watch?ab_channel=MEDomicsLab&v=Q4Y5xsvi9G0" %}

A detailed demonstration on renal cell carcinoma dataset can be found in the next page.
