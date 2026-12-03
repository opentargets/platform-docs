# Drug

## Overview

A drug in the Platform is understood as any bioactive molecule with drug-like properties as defined in the EMBL-EBI [ChEMBL](https://www.ebi.ac.uk/chembl/) database.



To further refine how we define a drug in the Platform, we subset ChEMBL's drugbase to capture molecules that meet the following criteria:

* Drugs for which the indication is known
* Drugs for which the target they modulate is identified
* Drugs that are listed in DrugBank
* Drugs that are acknowledged as chemical probes

A drug in the Platform might belong to different modalities, including small molecules, antibodies, or oligonucleotides among others. However, some biologic therapies such as vaccines, blood products, or cell therapies are not represented in our drug set. Moreover, the molecule-centric definition implies multi-ingredient drugs won't be represented and only their individual active moieties might be available on the site.

In the ChEMBL representation of drugs, a clear distinction is made between parent bioactive molecules and their corresponding child molecules. **Parent molecules** encompass the original, unmodified form of the active ingredient, while **child molecules** refer to modified versions, such as salts. In the Platform, both parent and child molecules are included, ensuring comprehensive coverage of the drug landscape.

For the **maximum clinical stage**, a parent molecule takes the most advanced stage among itself and its child molecules, while each child keeps its own stage, matching ChEMBL's `max_phase`. Indications are not collated to the parent molecule: each molecule shows the indications of the clinical reports that name it. See [Maximum clinical stage of a drug](clinical-report.md#maximum-clinical-stage-of-a-drug) for details and its effect on downstream views such as target prioritisation.

{% embed url="https://www.youtube.com/watch?v=2cHctti3aIQ" %}

## Drug annotation data sources

| Annotation data                                                                                                                | Data source                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| Molecule information, Drug warnings (black box and withdrawn warnings)                                                         | [ChEMBL](https://www.ebi.ac.uk/chembl/)                                                                         |
| Mechanisms of action                                                                                                           | [ChEMBL](https://www.ebi.ac.uk/chembl/) (`manual`) and [electronic mechanisms of action](clinical-report.md#electronic-mechanisms-of-action) inferred from trial registrations and the literature (`electronic`) |
| [Clinical Report](clinical-report.md)                                                                                          | [Open Targets](https://github.com/opentargets/pipeline/tree/main/pts/src/pts/transformers/clinical_mira)       |
| [Pharmacovigilance](pharmacovigilance.md)                                                                                      | [FAERS](https://www.fda.gov/drugs/surveillance/questions-and-answers-fdas-adverse-event-reporting-system-faers) |
| [Pharmacogenetics](pharmacogenetics.md)                                                                                        | [ClinPGx](https://www.clinpgx.org/)                                                                             |
| [Bibliography](../bibliography.md)                                                                                             | [Open Targets](../bibliography.md)                                                                              |

{% hint style="info" %}
Several drug annotations are produced with AI and machine learning models, including the clinical trial extraction and the electronic mechanisms of action. See [AI and machine learning in drug annotation](ai-and-machine-learning.md) for where and how they are used.
{% endhint %}
