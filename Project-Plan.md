## Need

As the IC/DoD continue to move to a more distributed, modernized digital environment for operations, they are adopting constructs that have accelerated software and platform development in the Tech sector. Namely, there is increasing adoption and reliance on permissive open-source dependencies in all aspects of the IC/DoD digital fabric (Client, Database, Data Services, Micro-Services/Workers, and Autonomy/AI). As such, the `software supply-chain`, of which open-source is a cornerstone, is now not just a issue of vendor selection and practice, but curation. The IC/DoD need technologies that 1) identify critical, essential open-source dependencies; 2) identify their risk posture; 3) provide decision-support for when to explore alternative (more austere) packages, or when to contribute to essential dependencies' 'trunk'.

## Objective

2022 ARLIS RISC interns will develop a proof-of-concept demonstration illustrating how software dependency auditing might result in aggregated, prioritized reports summarizing key risk  indicators of packages used across projects in larger product portfolios. This work informs how the IC/DoD might make tactical and strategic decisions on addressing open-source vulnerabilities with maximum impact on larger product portfolio's security posture. In turn, this provides a proof-of-concept for a class of technologies that allow the IC/DoD to balance ROI and security as they tactically consider how best to invest resources in the US National Software 'Supply Chain'.

## Approach

2022 ARLIS RISC Students will work with existing open-source libraries in-step with library developers at In-Q-Tel Labs. The core dependency of this project is IQTLabs' [open-source nutrition label project](https://github.com/IQTLabs/OSSNutritionLabelPrototypes). ARLIS RISC Interns will:

- modify the function of this application such that it aggregates information about open-source package dependency trees and security concerns across a range of products embedded in a larger of projects
- Interns use other ARLIS projects as an illustrative use-case
- work closely with sponsors and IQTLabs for instrumental and objective guidance.

The output of this project will provide a different level of inference for IC/DoD decision-makers as to how they can maximize ROI for investment in open-source projects given their footprint in a given mission set. Interns use other ARLIS projects as an illustrative use-case. 

### Assumptions:

1. 2022 ARLIS RISC interns will use existing prototype source code developed by IQTLabs found [here](https://github.com/IQTLabs/OSSNutritionLabelPrototypes). Additional documentation found at their [website](https://www.iqt.org/open-source-software-nutrition-labels-scaling-up-with-anaconda-python/)
2. 2022 ARLIS RISC interns will work directly with IQTLabs developers to frame objectives and receive instrumental support
3. 2022 ARLIS RISC will start prototyping using existing ARLIS open-code bases for larger system builds (Flagon, Superset)
4. ...

## Tasks:

...

| Task | Description | Accountable | Advisors |
|---|---|---|---|
| Data Collection | identify requirements for and develop web scraping capabilities to augment the AIID corpus (with AIID) | `mattyokan`, `James` | AIID |
| NLP | identify requirements for and develop NLP extraction libraries | `SarahWelvaert`, `rachelngordon` | ARLIS |
| Ontology Development | identify requirements for existing CSET Ontology and ATLAS framework (with MITRE) | `John`,`SarahWelvaert` | MITRE/ATLAS |
| AIID Alignment | Identify user access, exploration, and interaction requirements (with AIID) | `James` | AIID |

## Milestones:

| Task | Description | Entrance | Exit | Date |
|---|---|---|---|---|
| [NLP: Extract Org Names from Docs](https://github.com/UMD-ARLIS/AIID_KnowledgeGraph/wiki/NLP:-Extract-Org-Names-from-Docs) | Extract affected organization names from Docs programmatically, compare against pre-labeled AIID corpus | AIID corpus, NLTK | Precision, Accuracy Metrics for extracted org names | --- |
| Onto: Apply Subset of ATLAS onto to AIID | Impose subset of ATLAS ontology to AIID, query to see if we can't find the right organizations | AIID, NLTK, Atlas organization | Query demonstrating that we can discover the right AIID docus using AIID (not just CSET) | --- |