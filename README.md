# 🔬 Lesson 27 – FHIR SQL Builder & LLM Workflow Challenges

**Repository:** [pjamiesointersystems/fhirlesson27](https://github.com/pjamiesointersystems/fhirlesson27.git)  
**Authors:** Patrick Jamieson, M.D. · Russ Leftwich, M.D.  
**Affiliation:** InterSystems – Health Informatics Education

---

## 📘 Overview

This lab is part of the **FHIR Application Development Course**, Lesson 27:  
**_“FHIR SQL Builder & LLM Workflow Challenges”_**

The lesson is designed to help students **apply FHIR analytics and LLM concepts** covered in prior sessions through two realistic challenge-based scenarios. By completing this lab, students will strengthen their skills in querying clinical data, interpreting it, and generating clinical recommendations using AI tools.

---

## 🧭 Lab Objectives

- Analyze FHIR resources using **FHIR SQL Builder**
- Extract patient data for conditions like **hypertension**
- Process data using **Pandas in Jupyter notebooks**
- Generate care plans using **LLMs (e.g., Mistral)**
- Design and test **prompt-based clinical workflows**

---

## 🧪 Lab Structure

This lab includes **two sequential challenges**:

### 🔹 Challenge One: Hypertensive Cohort SQL Analysis

**Scenario:**  
At *Aurora Springs General Hospital*, your task is to extract and analyze hypertensive patients to determine correlations with age and gender.

**Key Tasks:**
- Use FHIR SQL Builder to define Patient and Observation mappings
- Build and publish a projection in the `DEMO` namespace
- Load data into Jupyter using the IRIS Python connector
- Compute patient ages and analyze systolic blood pressure
- Visualize age-gender correlations with Matplotlib

---

### 🔹 Challenge Two: LLM-Powered Care Planning for High-Risk Patients

**Scenario:**  
At *Wakefield Forest General Hospital*, identify high-risk patients with multiple co-morbidities and use an LLM to suggest care strategies.

**Key Tasks:**
- Query `Condition` and `MedicationRequest` FHIR tables
- Aggregate active conditions and medications per patient
- Analyze most frequent diagnoses
- Use LM Studio + Mistral to generate:
  - Quality management programs for top conditions
  - Personalized care plans based on clinical profiles

---

## 🛠️ Tools and Requirements

- **InterSystems IRIS for Health**
  - FHIR SQL Builder enabled
- **Python** with the following libraries:
  - `pandas`
  - `matplotlib`
  - `intersystems_iris`
- **Jupyter Notebook**
- **LLM Model:** `mistral-7b-instruct-v0.3` via [LM Studio](https://lmstudio.ai)

---

## 📂 Repository Contents

📁 /notebooks/ → Jupyter notebooks for both challenges
📁 /sql/ → SQL projection templates
📁 /slides/ → Lab slide deck (PowerPoint)
📄 README.md → This file


---

## 📌 Learning Goals Summary

| Skill Area | What You’ll Learn |
|------------|-------------------|
| **FHIR SQL Builder** | Creating transformations and projections on real FHIR data |
| **Pandas** | Data wrangling, merging, and group-level insights |
| **Matplotlib** | Generating patient cohort visualizations |
| **LLMs** | Designing clinical prompts and interpreting AI output |
| **Clinical Reasoning** | Translating data into care strategies using AI tools |

---

## 🧠 Key Takeaways

✅ SQL projections enable structured cohort discovery  
✅ Pandas + Matplotlib provide intuitive views of patient trends  
✅ LLMs extend your analytic pipeline into clinical decision support  
✅ FHIR + AI = actionable, explainable results

---

## 📞 Support

If you encounter issues or have questions:

- Open an issue in this repository  
- Contact [@patrick.jamieson](mailto:patrick.jamieson@intersystems.com)

---

## 📄 License

This lab is for educational use within the InterSystems FHIR training curriculum.  
© 2025 InterSystems Corporation. All rights reserved.

