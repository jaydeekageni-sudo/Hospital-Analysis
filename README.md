# Hospital-Analysis
A project analysing disease burden and patient flow in Kenya County Hospitals using Python determining the conditions that drive the most cases, how long patients stay in hospital, and which diseases place the highest demand on inpatient resources.
Overview

This project analyses patient records from a Kenya County Hospital to understand disease burden, patient flow, and resource utilisation patterns between 2021 and 2023. The goal was to identify which conditions place the greatest pressure on the hospital system, how patients move through the facility, and which diseases consume the most inpatient resources.

This project is personal to me. During my attachment at Kiambu County Referral Hospital and Ruiru Sub-County Hospital, one of my daily tasks was coding diseases using ICD-10 classification. I noticed that some conditions appeared in the records far more frequently than others and I always wondered why. This project is my attempt to answer that question using data.


Dataset


Source: Simulated dataset inspired by Kenya Ministry of Health disease surveillance reports and real clinical workflows observed during health records attachments
Period: January 2021 — December 2023
Rows: 84,958 patient records
Columns: 12


Columns included:

ColumnDescriptionPatient_IDUnique identifier per patient visitYear / MonthTime period of the visitDiseaseDiagnosed conditionICD10_CodeInternational Classification of Diseases codeDepartmentHospital ward or clinicAge_GroupPatient age bracketGenderMale or FemaleVisit_TypeOutpatient or InpatientLength_of_Stay_DaysNumber of days spent at the facilityOutcomeTreated & Discharged, Referred, Admitted, DAMA, Deceased

Diseases included:
Malaria, Diarrhoeal Disease, Respiratory Tract Infection, Hypertension,
Pneumonia, Urinary Tract Infection, Diabetes Mellitus, Anaemia,
Injuries & Trauma, Typhoid Fever, Skin Infections, HIV/AIDS Related,
Eye Infections, Tuberculosis, Malnutrition


Tools & Libraries


Python 3
Pandas
NumPy
Matplotlib
Seaborn
Google Colab



Project Structure

kenya-hospital-analysis/
kenya_hospital_data.csv              # Dataset used for analysis
kenya_hospital_analysis.ipynb        # Main analysis notebook
README.md                            # Project documentation


Key Findings

1. Malaria Is the Single Biggest Disease Burden

Malaria accounted for 13,110 cases which is nearly double the second most
common condition, Diarrhoeal Disease at 8,445 cases. Together with
Respiratory Tract Infections, these three conditions account for over
34% of all hospital visits.

2. Preventable Diseases Dominate the Top 5

Four of the top five conditions are largely preventable through
vaccination, clean water access, and community health education.
Strengthening prevention could significantly reduce hospital workload.

3. Pneumonia and TB Are the Most Resource Intensive

Despite lower case counts, Pneumonia (4.47 days avg stay) and
Tuberculosis (4.10 days) occupy beds far longer than common conditions
like Eye Infections (1.81 days),quietly consuming the most inpatient
resources.

4. 72% of Cases Are Outpatient

61,139 out of 84,958 patients were treated without admission. However,
the 28% inpatient cases represent the heaviest demand on beds, nursing
staff and medical supplies.

5. Hospital Workload Is Stable Across Years

Cases were consistent ;29,100 in 2021, 27,411 in 2022, and 28,447
in 2023 ,suggesting a predictable patient load useful for resource
planning with no major outbreak disruptions during this period.


Visualizations

The notebook includes the following charts:


Horizontal Bar Chart - Top 15 diseases by total case count
Horizontal Bar Chart - Average length of stay by disease
Pie Chart - Outpatient vs Inpatient patient split



How to Run


Clone or download this repository
Open kenya_hospital_analysis.ipynb in Jupyter Notebook or Google Colab
Upload kenya_hospital_data.csv to your Colab session
Run all cells from top to bottom


No additional installations required all libraries used are pre-installed in Google Colab.


Personal Note

My background in health records gave me a unique perspective on this
project. I understand what it feels like to sit at a hospital desk,
code a diagnosis, and move on to the next file without ever knowing
why that disease was so common or what the patterns looked like at
scale. Data analysis gave me the tools to finally answer those
questions  and that is exactly why I am pursuing this field.


Author

Jaydee Mwangi
Data analyst/scientist
GitHub: jaydeekageni-sudo
LinkedIn: Jaydee Mwangi


Disclaimer

The dataset used in this project is simulated and inspired by Kenya
Ministry of Health disease surveillance data and real clinical
workflows. It is intended purely for educational and portfolio purposes
and does not represent official hospital or government data.
