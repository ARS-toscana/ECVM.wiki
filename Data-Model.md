The ECVM script is composed of multiple steps. In each step, one or more datasets are required as input and one or more new datasets are produced as output. HTML files for immediate checks are also produced
This page described the data models of such datasets. Datasets are divided into three <a name="list">groups</a>: 

* [datasets to be exported](https://github.com/ARS-toscana/ECVM/wiki/Data-Model#export_list): datasets and csv
* [main datasets](https://github.com/ARS-toscana/ECVM/wiki/Data-Model#main_list): individual-level observations on PERSONS and on the study populations
* [HTML to be inspected](https://github.com/ARS-toscana/ECVM/wiki/Data-Model#html_list): these are HTML file containing rapid descriptions of the datasets to be exported and of the main individual-level datasets
* [functional datasets](https://github.com/ARS-toscana/ECVM/wiki/Data-Model#functional_list): inetremdiate steps to obtain the previous datasets

## <a name="export_list"></a> Datasets to be exported
<ul>
<li> flowcharts: 
   <ul>
    <li> <a href="#Flowchart_basic ">Flowchart_basic_exclusion_criteria </li>
    <li> <a href="#Flowchart ">Flowchart_exclusion_criteria </li>
    <li> <a href="#Flowchart_QC_criteria">Flowchart_QC_criteria</li>
    <li> <a href="#Flowchart_doses">Flowchart_doses</li>
   </ul>
<li> Data model for descriptives study population: 
   <ul>
     <li> <a href="#descriptive_dataset_age_studystart">D4_descriptive_dataset_age_studystart</li>
     <li> <a href="#descriptive_dataset_ageband_studystart">D4_descriptive_dataset_ageband_studystart</li>
     <li> <a href="#descriptive_dataset_sex_studystart">D4_descriptive_dataset_sex_studystart</li>
     <li> <a href="#descriptive_dataset_covariate_studystart">D4_descriptive_dataset_covariate_studystart</li>
     <li> <a href="#followup_fromstudystart">D4_ followup_fromstudystart</li>

   </ul>


<li> Data models for descriptives study population at vaccination: 
   <ul>
     <li> <a href="#descriptive_dataset_age_vax1">D4_descriptive_dataset_age_vax1</li>
     <li> <a href="#descriptive_dataset_ageband_vax">D4_descriptive_dataset_ageband_vax</li>
     <li> <a href="#descriptive_dataset_sex_vaccination">D4_descriptive_dataset_sex_vaccination</li>
     <li> <a href="#descriptive_dataset_covariate_vax">D4_descriptive_dataset_covariate_vax</li>
     <li> <a href="#followup_from_vax">D4_followup_from_vax</li>
   </ul>

<li> Data Model for doses of vaccination: 
   <ul>
     <li> <a href="#table_QC_dose_derived">table_QC_dose_derived</li>
     <li> <a href="#doses_weeks">D4_doses_weeks</li>
     <li> <a href="#distance_doses">D4_distance_doses</li>
   </ul>

<li> Code counts : 
   <ul>
     <li> <a href="#counts_in_CDMinstance">code_counts_in_CDMinstance</li>
     <li> <a href="#counts_in_study_population">code_counts_in_study_population_OUTCOME_YYYY</li>
     <li> <a href="#all_components">all_components_OUTCOME</li>
   </ul>
</li>

<li> PersonTime benefits: 
   <ul>
     <li> <a href="#D4_persontime_benefit_week">D4_persontime_benefit_week</li>
     <li> <a href="#D4_persontime_benefit_year">D4_persontime_benefit_year</li>
   </ul>
</li>

<li>  IR benefits: 
   <ul>
     <li> <a href="#D4_IR_benefit_fup">D4_IR_benefit_fup</li>
     <li> <a href="#D4_IR_benefit_week">D4_IR_benefit_week</li>
   </ul>
</li>

<li> datasets for dashboard: 
<ul>
<li> <a href="#t1">DOSES_BIRTHCOHORTS</a></li>
<li> <a href="#t2">DOSES_RISKFACTORS</a></li>
<li> <a href="#t3">COVERAGE_BIRTHCOHORTS</a></li>
<li> <a href="#t4">COVERAGE_RISKFACTORS</a></li>
<li> <a href="#t5">RISK_BIRTHCOHORTS_CALENDARTIME</a></li>
<li> <a href="#t6">RISK_RISKFACTORS_TIMESINCEVACCINATION</a></li>
<li> <a href="#t7">RISK_BIRTHCOHORTS_TIMESINCEVACCINATION </a></li>
<li> <a href="#t8">RISK_RISKFACTORS_CALENDARTIME</a></li>
<li> <a href="#t9">BENEFIT_BIRTHCOHORTS_CALENDARTIME</a></li>
<li> <a href="#t10">BENEFIT_RISKFACTORS_CALENDARTIME</a></li>
<li> <a href="#t11">BENEFIT_BIRTHCOHORTS_TIMESINCEVACCINATION</a></li>
<li> <a href="#t12">BENEFIT_RISKFACTORS_TIMESINCEVACCINATION</a></li>

</ul>


# <a name="main_list"></a> Main datasets
<br>

<ul>
<li> <a href="#study_source_population">D4_study_source_population<I></a></li>
<li> <a href="#study_population">D3_study_population<I></a></li>
<li> <a href="#vaccin_cohort">D3_vaccin_cohort<I></a></li>
<li> <a href="#vaxweeks">D3_vaxweeks<I></a></li>

<li> data model for individual-level exclusion criteria: 
   <ul>
     <li> <a href="#PERSONS_with_basic_exclusion_criteria ">D3_PERSONS_with_basic_exclusion_criteria </li>
     <li> <a href="#source_population_exclusion_criteria ">D3_source_population_exclusion_criteria </li>
   </ul>

</ul>

## <a name="html_list"></a> HTML to be inspected
* [COVERAGE BIRTHCOHORTS](https://ars-toscana.github.io/ECVM/HTML_COVERAGE_BIRTHCOHORTS_description.html)
* [DOSES BIRTHCOHORTS](https://ars-toscana.github.io/ECVM/HTML_DOSES_BIRTHCOHORTS_description.html)
* [Flowchart doses](https://ars-toscana.github.io/ECVM/HTML_Flowchart_doses_description.html)


## <a name="functional_list"></a> Functional datasets













<br>
<br>
<br>
<a name="t1"></a><hr />
<br>
<br>
<br>

### DOSES_BIRTHCOHORTS

|     Name               |     Description                                                                                       |     Format/Vocabulary                                                                                                         |     Comments                                                                               |
|------------------------|-------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
|     datasource         |                                                                                                       |     ARS<br> BIFAP<br> CPRD<br> PHARMO                                                                                         |                                                                                            |
|     week               |     Monday of the   week                                                                              |     YYYYMMDD     eg     20210104                                                                                              |                                                                                            |
|     vx_manufacturer    |                                                                                                       |     Pfizer<br> Moderna<br> AstraZeneca<br> J&J<br> …                                                                          |                                                                                            |
|     dose               |                                                                                                       |     1 = dose 1<br> 2 = dose 2<br> UKN = unknown   dose                                                                       |     complete dose   will be 1 for vaccines with 1 dose, and 2 for vaccines with 2 doses    |
|     birth_cohort       |     Classification   of birth year                                                                    |     <1940<br> 1940-1949<br> 1950-1959<br> 1960-1969<br> 1970-1979<br> 1980-1989<br> 1990+     all_birth   cohorts: any age    |                                                                                            |
|     N                  |     number of doses   administered in this week for this vaccine manufacturer in this birth cohort    |     int                                                                                                                       |                                                                                            |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="t2"></a><hr />
<br>
<br>
<br>

### DOSES_RISKFACTORS

|     Name               |     Description                                                                                                            |     Format/Vocabulary                                                                                                                                                                                                                                                                                                               |     Comments                                                                               |
|------------------------|----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
|     datasource         |                                                                                                                            |     ARS<br> BIFAP<br> CPRD<br> PHARMO                                                                                                                                                                                                                                                                                               |                                                                                            |
|     week               |     Monday of the   week                                                                                                   |     YYYYMMDD     eg     20210104                                                                                                                                                                                                                                                                                                    |                                                                                            |
|     vx_manufacturer    |                                                                                                                            |     Pfizer<br> Moderna<br> AstraZeneca<br> J&J<br> …                                                                                                                                                                                                                                                                                |                                                                                            |
|     dose               |                                                                                                                            |     1 = dose 1<br> 2 = dose 2<br> UKN = unknown   dose                                                                                                                                                                                                                                                                             |     complete dose   will be 1 for vaccines with 1 dose, and 2 for vaccines with 2 doses    |
|     riskfactor         |                                                                                                                            |     "COVCANCER":   cancer<br> "COVCOPD":   Chronic obstructive pulmonary disease<br> "COVHIV":   HIV<br> "COVCKD":   chronic kidney disease<br> "COVDIAB":   diabetes<br> "COVOBES":   severe obesity<br> "COVSICKLE":   Sickle disease<br> “IMMUNOSUPPR”:   users of immunosuppressants<br> all_risk_factors:   any risk factor    |                                                                                            |
|     N                  |     number of doses   administered in this week for this vaccine manufacturer in the population   with this risk factor    |     int                                                                                                                                                                                                                                                                                                                             |                                                                                            |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="t3"></a><hr />
<br>
<br>
<br>

### COVERAGE_BIRTHCOHORTS
|     Name               |     Description                                                                                                               |     Format/Vocabulary                                                                                                         |     Comments                                                                               |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
|     datasource         |                                                                                                                               |     ARS<br> BIFAP<br> CPRD<br> PHARMO                                                                                         |                                                                                            |
|     week               |     Monday of the   week                                                                                                      |     YYYYMMDD     eg     20210104                                                                                              |                                                                                            |
|     vx_manufacturer    |                                                                                                                               |     Pfizer<br> Moderna<br> AstraZeneca<br> J&J<br> …                                                                          |                                                                                            |
|     dose               |                                                                                                                               |     1 = dose 1<br> 2 = dose 2<br> UKN = unknown   dose                                                                       |     complete dose   will be 1 for vaccines with 1 dose, and 2 for vaccines with 2 doses    |
|     birth_cohort       |     Classification   of birth year                                                                                            |     <1940<br> 1940-1949<br> 1950-1959<br> 1960-1969<br> 1970-1979<br> 1980-1989<br> 1990+<br> all_birth_cohorts:   any age    |                                                                                            |
|     percentage         |     percentage of   persons with a record of that dose before or during this week, computed as   specified in the protocol    |     int in [0,100]                                                                                                            |                                                                                            |


<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="t4"></a><hr />
<br>
<br>
<br>

### COVERAGE_RISKFACTORS

|     Name               |     Description                                                                                                               |     Format/Vocabulary                                                                                                                                                                                                                                                                                                               |     Comments                                                                               |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
|     datasource         |                                                                                                                               |     ARS<br> BIFAP<br> CPRD<br> PHARMO                                                                                                                                                                                                                                                                                               |                                                                                            |
|     week               |     Monday of the   week                                                                                                      |     YYYYMMDD     eg     20210104                                                                                                                                                                                                                                                                                                    |                                                                                            |
|     vx_manufacturer    |                                                                                                                               |     Pfizer<br> Moderna  <br>   AstraZeneca<br> J&J     …                                                                                                                                                                                                                                                                                |                                                                                            |
|     dose               |                                                                                                                               |     1 = dose 1<br> 2 = dose 2<br> UKN = unknown   dose                                                                                                                                                                                                                                                                             |     complete dose   will be 1 for vaccines with 1 dose, and 2 for vaccines with 2 doses    |
|     riskfactor         |                                                                                                                               |     "COVCANCER":   cancer<br> "COVCOPD":   Chronic obstructive pulmonary disease<br> "COVHIV":   HIV<br> "COVCKD":   chronic kidney disease<br> "COVDIAB":   diabetes<br> "COVOBES":   severe obesity<br> "COVSICKLE":   Sickle disease<br> “IMMUNOSUPPR”:   users of immunosuppressants<br> all_risk_factors:   any risk factor    |                                                                                            |
|     percentage         |     percentage of   persons with a record of that dose before or during this week, computed as   specified in the protocol    |     int in [0,100]                                                                                                                                                                                                                                                                                                                  |                                                                                            |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="t5"></a><hr />
<br>
<br>
<br>

### RISK_BIRTHCOHORTS_CALENDARTIME

|     Name               |     Description                                                                                                                                         |     Format/Vocabulary                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |     Comments                                                                                                                                                           |
|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     datasource         |                                                                                                                                                         |     ARS<br> BIFAP<br> CPRD<br> PHARMO                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |                                                                                                                                                                        |
|     week               |     Monday of the   week                                                                                                                                |     YYYYMMDD     eg     20210104                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |     Persons who have a second dose have their person   time discarded from the count associated to the first dose                                                      |
|     vx_manufacturer    |                                                                                                                                                         |     Pfizer<br> Moderna<br> AstraZeneca<br> J&J<br> …<br> none: value for   unvaccinated (i.e. dose = no_dose)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                        |
|     dose               |                                                                                                                                                         |     1 = dose 1<br> 2 = dose 2<br> COMP = complete   dose<br> UKN = unknown   dose<br> any_dose = any   dose<br> no_dose =   unvaccinated                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |     complete dose   will be 1 for vaccines with 1 dose, and 2 for vaccines with 2 doses           unvaccinated are   persons with no past record of any vaccination    |
|     birth_cohort       |     Classification   of birth year                                                                                                                      |     <1940<br> 1940-1949<br> 1950-1959<br> 1960-1969<br> 1970-1979<br> 1980-1989<br> 1990+<br> all_birth_cohorts: any age                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |                                                                                                                                                                        |
|     AESI               |                                                                                                                                                         |     CAD =    Coronary Artery Disease<br> GBS =    Guillain  Barre Syndrome<br> ADEM =  ADEM<br> NARCOLEPSY =    Narcolepsy<br> ACUASEARTHRITIS = Acute_Aseptic_Arthritis<br> DM =  Diabetes   mellitus<br> IDIOTHROM =    Idiopathic thrombocytopenia<br> MICROANGIO =    Microangiopathy<br> HF =  Heart   Failure<br> STRCARD =    Stress Cardiomyopathy<br> ARR =    Arrhythmia<br> MYOCARD =    Myocarditis, Pericarditis<br> COAGDIS =  Coagulation disorders <br> SOCV =  Single   Organ Cutaneous Vasc<br> ALI =  Acute   Liver Injury<br> AKI =  Acute   Kidney Injury<br> GENCONV =    Generalized convulsion     MENINGOENC =    Meningoencephalitis<br> ARD =  Acute   Respiratory Distress<br> ERYTH =    Erythema multiforme<br> CHILBLAIN =    Chilblain like lesions     ANOSMIA =    Anosmia, ageusia<br> ANAPHYL =    Anaphylaxis<br> MISCC =  MIS-C<br> TRANSMYELITIS =    transverse myelitis<br> SUDDENDEAT = Sudden Death    |     Algorithms for   AESI may be multiple, this may affect vocabulary of this variable                                                                                 |
|     IR                 |     incidence rate   of this AESI in this week in person time already exposed to this dose of this   vaccine in the population with this risk factor    |     float                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                        |
|     lb                 |     lower 95%   confidence interval  bound for the IR                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |                                                                                                                                                                        |
|     ub                 |     upper 95%   confidence interval  bound for the IR                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |                                                                                                                                                                        |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="t6"></a><hr />
<br>
<br>
<br>

### RISK_RISKFACTORS_TIMESINCEVACCINATION

|     Name                      |     Description                                                                                                                      |     Format/Vocabulary                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |     Comments                                                                                                                                                           |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     datasource                |                                                                                                                                      |     ARS<br> BIFAP<br> CPRD<br> PHARMO                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |                                                                                                                                                                        |
|     week_since_vaccination    |     week since   vaccination with this dose; for unvaccinated …                                                                      |     integer                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |     Persons who have a second dose have their person   time discarded from the count associated to the first dose                                                      |
|     vx_manufacturer           |                                                                                                                                      |     Pfizer<br> Moderna<br> AstraZeneca<br> J&J     …     none: value for   unvaccinated (i.e. dose = no_dose)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                        |
|     dose                      |                                                                                                                                      |     1 = dose 1<br> 2 = dose 2<br> COMP = complete   dose<br> UKN = unknown   dose<br> any_dose = any   dose<br> no_dose =   unvaccinated                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |     complete dose   will be 1 for vaccines with 1 dose, and 2 for vaccines with 2 doses           unvaccinated are   persons with no past record of any vaccination    |
|     riskfactor                |                                                                                                                                      |     "COVCANCER":   cancer<br> "COVCOPD":   Chronic obstructive pulmonary disease<br> "COVHIV":   HIV<br> "COVCKD":   chronic kidney disease     "COVDIAB":   diabetes<br> "COVOBES":   severe obesity<br> "COVSICKLE":   Sickle disease<br> “IMMUNOSUPPR”:   users of immunosuppressants     all_risk_factors:   any risk factor                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                        |
|     AESI                      |                                                                                                                                      |     CAD =  Coronary   Artery Disease<br> GBS =    Guillain  Barre Syndrome<br> ADEM =  ADEM<br> NARCOLEPSY =    Narcolepsy<br> ACUASEARTHRITIS = Acute_Aseptic_Arthritis<br> DM =  Diabetes   mellitus<br> IDIOTHROM =    Idiopathic thrombocytopenia<br> MICROANGIO =    Microangiopathy<br> HF =  Heart Failure<br> STRCARD =    Stress Cardiomyopathy<br> ARR =    Arrhythmia<br> MYOCARD =    Myocarditis, Pericarditis<br> COAGDIS =    Coagulation disorders     SOCV =  Single   Organ Cutaneous Vasc<br> ALI =  Acute   Liver Injury<br> AKI =  Acute   Kidney Injury<br> GENCONV =    Generalized convulsion     MENINGOENC =    Meningoencephalitis<br> ARD =  Acute   Respiratory Distress<br> ERYTH =    Erythema multiforme<br> CHILBLAIN =    Chilblain like lesions     ANOSMIA =    Anosmia, ageusia<br> ANAPHYL =    Anaphylaxis<br> MISCC =  MIS-C<br> TRANSMYELITIS =    transverse myelitis<br> SUDDENDEAT = Sudden Death    |                                                                                                                                                                        |
|     IR                        |     incidence rate   of this AESI in this week in person time already exposed to this dose of this   vaccine in this birth cohort    |     float                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                        |
|     lb                        |     lower 95%   confidence interval  bound for the IR                                                                                |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |                                                                                                                                                                        |
|     ub                        |     upper 95%   confidence interval  bound for the IR                                                                                |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |                                                                                                                                                                        |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="t7"></a><hr />
<br>
<br>
<br>

### RISK_BIRTHCOHORTS_TIMESINCEVACCINATION 

|     Name                      |     Description                                                                                                                                         |     Format/Vocabulary                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |     Comments                                                                                                                                                           |
|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     datasource                |                                                                                                                                                         |     ARS<br>BIFAP<br>CPRD<br>PHARMO                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |                                                                                                                                                                        |
|     week_since_vaccination    |     week since   vaccination with this dose; for unvaccinated …                                                                                         |     integer                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |     Persons who have a second dose have their person   time discarded from the count associated to the first dose                                                      |
|     vx_manufacturer           |                                                                                                                                                         |     Pfizer <br>Moderna<br>AstraZeneca <br>J&J <br> … <br> none: value for   unvaccinated (i.e. dose = no_dose)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                        |
|     dose                      |                                                                                                                                                         |     1 = dose 1 <br>2 = dose 2<br> COMP = complete   dose<br> UKN = unknown   dose  <br> any_dose = any   dose  <br> no_dose =   unvaccinated                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |     complete dose   will be 1 for vaccines with 1 dose, and 2 for vaccines with 2 doses           unvaccinated are   persons with no past record of any vaccination    |
|     birth_cohort              |     Classification   of birth year                                                                                                                      |     <1940  <br>   1940-1949   <br>  1950-1959  <br>   1960-1969   <br>  1970-1979  <br>   1980-1989  <br>   1990+     all_birth_cohorts: any age                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |                                                                                                                                                                        |
|     AESI                      |                                                                                                                                                         |     CAD =    Coronary Artery Disease    <br> GBS =    Guillain  Barre Syndrome <br>    ADEM =  ADEM     <br> NARCOLEPSY =    Narcolepsy   <br>  ACUASEARTHRITIS = Acute_Aseptic_Arthritis  <br>    DM =  Diabetes   mellitus  <br>   IDIOTHROM =    Idiopathic thrombocytopenia  <br>   MICROANGIO =    Microangiopathy <br>    HF =  Heart   Failure   <br>  STRCARD =    Stress Cardiomyopathy   <br>  ARR =    Arrhythmia  <br>   MYOCARD =    Myocarditis, Pericarditis  <br>   COAGDIS =  Coagulation disorders    <br> SOCV =  Single   Organ Cutaneous Vasc   <br>  ALI =  Acute   Liver Injury    <br> AKI =  Acute   Kidney Injury    <br> GENCONV =    Generalized convulsion   <br>  MENINGOENC =    Meningoencephalitis   <br>  ARD =  Acute   Respiratory Distress   <br>  ERYTH =    Erythema multiforme   <br>  CHILBLAIN =    Chilblain like lesions   <br>  ANOSMIA =    Anosmia, ageusia  <br>   ANAPHYL =    Anaphylaxis    <br> MISCC =  MIS-C   <br>  TRANSMYELITIS =    transverse myelitis    <br> SUDDENDEAT = Sudden Death    |     Algorithms for   AESI may be multiple, this may affect vocabulary of this variable                                                                                 |
|     IR                        |     incidence rate   of this AESI in this week in person time already exposed to this dose of this   vaccine in the population with this risk factor    |     float                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                        |
|     lb                        |     lower 95%   confidence interval  bound for the IR                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |                                                                                                                                                                        |
|     ub                        |     upper 95%   confidence interval  bound for the IR                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |                                                                                                                                                                        |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="t8"></a><hr />
<br>
<br>
<br>

### RISK_RISKFACTORS_CALENDARTIME

|     Name               |     Description                                                                                                                      |     Format/Vocabulary                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |     Comments                                                                                                                                                           |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     datasource         |                                                                                                                                      |     ARS  <br>   BIFAP   <br>  CPRD <br>    PHARMO                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                        |
|     week               |     Monday of the   week                                                                                                             |     YYYYMMDD     eg     20210104                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |     Persons who have a second dose have their person   time discarded from the count associated to the first dose                                                      |
|     vx_manufacturer    |                                                                                                                                      |     Pfizer  <br>   Moderna   <br>  AstraZeneca <br>    J&J  <br>   …  <br>   none: value for   unvaccinated (i.e. dose = no_dose)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |                                                                                                                                                                        |
|     dose               |                                                                                                                                      |     1 = dose 1   <br>   2 = dose 2  <br>  COMP = complete   dose   <br>  UKN = unknown   dose  <br>   any_dose = any   dose   <br>  no_dose =   unvaccinated                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |     complete dose   will be 1 for vaccines with 1 dose, and 2 for vaccines with 2 doses           unvaccinated are   persons with no past record of any vaccination    |
|     riskfactor         |                                                                                                                                      |     "COVCANCER":   cancer    <br> "COVCOPD":   Chronic obstructive pulmonary disease    <br> "COVHIV":   HIV    <br> "COVCKD":   chronic kidney disease    <br> "COVDIAB":   diabetes    <br> "COVOBES":   severe obesity    <br> "COVSICKLE":   Sickle disease    <br> “IMMUNOSUPPR”:   users of immunosuppressants     <br> all_risk_factors:   any risk factor                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                        |
|     AESI               |                                                                                                                                      |     CAD =    Coronary Artery Disease   <br>  GBS =    Guillain  Barre Syndrome  <br>   ADEM =  ADEM   <br>  NARCOLEPSY =    Narcolepsy     <br>ACUASEARTHRITIS = Acute_Aseptic_Arthritis  <br>    DM =  Diabetes   mellitus   <br>  IDIOTHROM =    Idiopathic thrombocytopenia  <br>   MICROANGIO =    Microangiopathy  <br>   HF =  Heart   Failure  <br>   STRCARD =    Stress Cardiomyopathy   <br>  ARR =    Arrhythmia   <br>  MYOCARD =    Myocarditis, Pericarditis  <br>   COAGDIS =    Coagulation disorders    <br> SOCV =  Single   Organ Cutaneous Vasc  <br>   ALI =  Acute   Liver Injury    <br> AKI =  Acute   Kidney Injury  <br>   GENCONV =    Generalized convulsion   <br>  MENINGOENC =    Meningoencephalitis    <br> ARD =  Acute Respiratory   Distress  <br>   ERYTH =    Erythema multiforme    <br> CHILBLAIN =    Chilblain like lesions   <br>  ANOSMIA =    Anosmia, ageusia    <br> ANAPHYL =    Anaphylaxis    <br> MISCC =  MIS-C <br>    TRANSMYELITIS =    transverse myelitis  <br>   SUDDENDEAT = Sudden Death    |     Algorithms for   AESI may be multiple, this may affect vocabulary of this variable                                                                                 |
|     IR                 |     incidence rate   of this AESI in this week in person time already exposed to this dose of this   vaccine in this birth cohort    |     float                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                        |
|     lb                 |     lower 95%   confidence interval  bound for the IR                                                                                |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                        |
|     ub                 |     upper 95%   confidence interval  bound for the IR                                                                                |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                        |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="t9"></a><hr />
<br>
<br>
<br>

### BENEFIT_BIRTHCOHORTS_CALENDARTIME

|     Name            |     Description                                                                                                                      |     Format/Vocabulary                                                                                                                                                            |     Comments                                                                                                                                                           |
|---------------------|--------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     datasource      |                                                                                                                                      |     ARS   <br>    BIFAP   <br>   CPRD    <br>   PHARMO                                                                                                                                            |                                                                                                                                                                        |
|     week            |     Monday of the   week                                                                                                             |     YYYYMMDD     eg     20210104                                                                                                                                                 |     Persons who have a second dose have their person   time discarded from the count associated to the first dose                                                      |
|     Type_vax1       |                                                                                                                                      |     Pfizer    <br>   Moderna   <br>    AstraZeneca  <br>     J&J   <br>    …    <br>   none: value for unvaccinated (i.e. dose = no_dose)                                                                      |                                                                                                                                                                        |
|     Type_vax_2      |                                                                                                                                      |     Pfizer   <br>    Moderna  <br>     AstraZeneca   <br>    J&J?  <br>     …     <br>  none: value   for unvaccinated or for those with dose ==1                                                              |                                                                                                                                                                        |
|     dose            |                                                                                                                                      |     1 = dose 1    <br>    2 = dose 2   <br>    COMP = complete   dose     <br>  UKN = unknown   dose  <br>     any_dose = any   dose   <br>    no_dose =   unvaccinated                                        |     complete dose   will be 1 for vaccines with 1 dose, and 2 for vaccines with 2 doses           unvaccinated are   persons with no past record of any vaccination    |
|     birth_cohort    |     Classification   of birth year                                                                                                   |     <1940    <br>   1940-1949   <br>    1950-1959    <br>   1960-1969    <br>   1970-1979   <br>    1980-1989     <br>  1990+      <br> all_birth_cohorts: any age                                                         |                                                                                                                                                                        |
|     COVID           |                                                                                                                                      |     COVID = any recording of COVID-19    <br>   COVID_REGISTRY = any recording of COVID     <br>  COVID_HOSP = hospitalisation for COVID-19  <br>     COVID_DEATH = death due to COVID-19          |     Algorithms for   COVID may be multiple, this may affect vocabulary of this variable                                                                                |
|     IR              |     incidence rate   of this severity level of COVID in this week in person time already exposed to this dose of this   vaccine in this birth cohort    |     float                                                                                                                                                                        |                                                                                                                                                                        |
|     lb              |     lower 95%   confidence interval  bound for the IR                                                                                |                                                                                                                                                                                  |                                                                                                                                                                        |
|     ub              |     upper 95%   confidence interval  bound for the IR                                                                                |                                                                                                                                                                                  |                                                                                                                                                                        |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="t10"></a><hr />
<br>
<br>
<br>

### BENEFIT_RISKFACTORS_CALENDARTIME

|     Name          |     Description                                                                                                                                         |     Format/Vocabulary                                                                                                                                                                                                                                                                                               |     Comments                                                                                                                                                           |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     datasource    |                                                                                                                                                         |     ARS  <br>   BIFAP  <br>   CPRD   <br>  PHARMO                                                                                                                                                                                                                                                                               |                                                                                                                                                                        |
|     week          |     Monday of the week                                                                                                                                  |     YYYYMMDD     eg     20210104                                                                                                                                                                                                                                                                                    |     Persons who   have a second dose have their person time discarded from the count associated   to the first dose                                                    |
|     Type_vax1     |                                                                                                                                                         |     Pfizer   <br>  Moderna  <br>   AstraZeneca   <br>  J&J    <br> …   <br>  none: value   for unvaccinated (i.e. dose = no_dose)                                                                                                                                                                                                       |                                                                                                                                                                        |
|     Type_vax_2    |                                                                                                                                                         |     Pfizer  <br>   Moderna   <br>  AstraZeneca   <br>  J&J? <br>    …  <br>   none: value for   unvaccinated or for those with dose ==1                                                                                                                                                                                                 |                                                                                                                                                                        |
|     dose          |                                                                                                                                                         |     1 = dose 1    <br>  2 = dose 2  <br>   COMP = complete dose   <br>  UKN = unknown dose   <br>  any_dose = any dose   <br>  no_dose = unvaccinated                                                                                                                                                                                   |     complete dose will be 1 for vaccines with 1 dose,   and 2 for vaccines with 2 doses           unvaccinated are persons with no past record of any   vaccination    |
|     riskfactor    |                                                                                                                                                         |     "COVCANCER": cancer  <br>   "COVCOPD": Chronic obstructive pulmonary   disease  <br>   "COVHIV": HIV     "COVCKD": chronic kidney disease     <br>"COVDIAB": diabetes  <br>   "COVOBES": severe obesity  <br>   "COVSICKLE": Sickle disease    <br> “IMMUNOSUPPR”: users of immunosuppressants   <br>  all_risk_factors: any risk factor    |                                                                                                                                                                        |
|     COVID         |                                                                                                                                                         |     COVID = any recording of COVID-19   <br>  COVID_REGISTRY = any recording of COVID   <br>  COVID_HOSP = hospitalisation for COVID-19   <br>  COVID_DEATH = death due to COVID-19                                                                                                                                             |     Algorithms for COVID may be multiple, this may   affect vocabulary of this variable                                                                                |
|     IR            |     incidence rate of this severity level of COVID in this week in person   time already exposed to this dose of this vaccine in the population with this   risk factor    |     float                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                        |
|     lb            |     lower 95% confidence interval  bound for the IR                                                                                                     |                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                        |
|     ub            |     upper 95% confidence interval  bound for the IR                                                                                                     |                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                        |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="t11"></a><hr />
<br>
<br>
<br>

### BENEFIT_BIRTHCOHORTS_TIMESINCEVACCINATION

|     Name                      |     Description                                                                                                                  |     Format/Vocabulary                                                                                                                                                                                                                                                                                                               |     Comments                                                                                                                                                           |
|-------------------------------|----------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     datasource                |                                                                                                                                  |     ARS  <br>   BIFAP  <br>   CPRD   <br>  PHARMO                                                                                                                                                                                                                                                                                               |                                                                                                                                                                        |
|     week_since_vaccination    |     week since   vaccination with this dose; for unvaccinated …                                                                  |     integer                                                                                                                                                                                                                                                                                                                         |     Persons who have a second dose have their person   time discarded from the count associated to the first dose                                                      |
|     Type_vax1                 |                                                                                                                                  |     Pfizer   <br>  Moderna<br>    AstraZeneca<br>     J&J  <br>   …  <br>   none: value for unvaccinated (i.e. dose = no_dose)                                                                                                                                                                                                                         |                                                                                                                                                                        |
|     Type_vax_2                |                                                                                                                                  |     Pfizer  <br>   Moderna   <br>  AstraZeneca  <br>   J&J? <br>    …   <br>  none: value   for unvaccinated or   for those with dose ==1                                                                                                                                                                                                               |     complete dose   will be 1 for vaccines with 1 dose, and 2 for vaccines with 2 doses           unvaccinated are   persons with no past record of any vaccination    |
|     riskfactor                |                                                                                                                                  |     "COVCANCER":   cancer  <br>   "COVCOPD":   Chronic obstructive pulmonary disease  <br>   "COVHIV":   HIV  <br>   "COVCKD":   chronic kidney disease    <br> "COVDIAB":   diabetes  <br>   "COVOBES":   severe obesity   <br>  "COVSICKLE":   Sickle disease    <br> “IMMUNOSUPPR”:   users of immunosuppressants     all_risk_factors:   any risk factor    |                                                                                                                                                                        |
|     COVID                     |                                                                                                                                  |     COVID = any recording of COVID-19  <br>   COVID_REGISTRY = any recording of COVID    <br> COVID_HOSP = hospitalisation for COVID-19   <br>  COVID_DEATH = death due to COVID-19                                                                                                                                                             |     Algorithms for   COVID may be multiple, this may affect vocabulary of this variable                                                                                |
|     IR                        |     incidence rate  of this severity level of COVID in this week in person time already exposed to this dose of this   vaccine in this birth cohort    |     float                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                        |
|     lb                        |     lower 95%   confidence interval  bound for the IR                                                                            |                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                        |
|     ub                        |     upper 95%   confidence interval  bound for the IR                                                                            |                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                        |


<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="t12"></a><hr />
<br>
<br>
<br>

### BENEFIT_RISKFACTORS_TIMESINCEVACCINATION

|     Name                      |     Description                                                                                                                                     |     Format/Vocabulary                                                                                                                                                            |     Comments                                                                                                                                                           |
|-------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     datasource                |                                                                                                                                                     |     ARS   <br>  BIFAP  <br>   CPRD <br>    PHARMO                                                                                                                                            |                                                                                                                                                                        |
|     week_since_vaccination    |     week since   vaccination with this dose; for unvaccinated …                                                                                     |     integer                                                                                                                                                                      |     Persons who have a second dose have their person   time discarded from the count associated to the first dose                                                      |
|     Type_vax1                 |                                                                                                                                                     |     Pfizer  <br>   Moderna  <br>   AstraZeneca<br>     J&J <br>    …  <br>   none: value for unvaccinated (i.e. dose = no_dose)                                                                      |                                                                                                                                                                        |
|     Type_vax_2                |                                                                                                                                                     |     Pfizer   <br>  Moderna   <br>  AstraZeneca    <br> J&J?  <br>   …   <br>  none: value   for unvaccinated or for those with dose ==1                                                              |                                                                                                                                                                        |
|     dose                      |                                                                                                                                                     |     1 = dose 1   <br>   2 = dose 2   <br>  COMP = complete   dose   <br>  UKN = unknown   dose  <br>   any_dose = any   dose    <br> no_dose =   unvaccinated                                        |     complete dose   will be 1 for vaccines with 1 dose, and 2 for vaccines with 2 doses           unvaccinated are   persons with no past record of any vaccination    |
|     birth_cohort              |     Classification   of birth year                                                                                                                  |     <1940  <br>   1940-1949   <br>  1950-1959  <br>   1960-1969   <br>  1970-1979  <br>   1980-1989   <br>  1990+  <br>   all_birth_cohorts: any age                                                         |                                                                                                                                                                        |
|     COVID                     |                                                                                                                                                     |     COVID = any recording of COVID-19    <br> COVID_REGISTRY = any recording of COVID   <br>  COVID_HOSP = hospitalisation for COVID-19   <br>  COVID_DEATH = death due to COVID-19          |     Algorithms for   COVID may be multiple, this may affect vocabulary of this variable                                                                                |
|     IR                        |     incidence rate of this severity level of COVID in this week in person time already exposed to this dose of this   vaccine in the population with this risk factor    |     float                                                                                                                                                                        |                                                                                                                                                                        |
|     lb                        |     lower 95%   confidence interval  bound for the IR                                                                                               |                                                                                                                                                                                  |                                                                                                                                                                        |
|     ub                        |     upper 95%   confidence interval  bound for the IR                                                                                               |                                                                                                                                                                                  |                                                                                                                                                                        |









































































<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="study_source_population"></a><hr />
<br>
<br>
<br>

### D4_study_source_population
The **unit of observation** of this table is all the persons that have an observation period overlapping 01-01-2020.

|     variable                              |     Description                                                                                                                                                        |     format       |     vocabulary            |     comments    |
|-------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|---------------------------|-----------------|
|     person_id                             |     unique person   identifier                                                                                                                                         |                  |     from cdm   persons    |                 |
|     sex                                   |     sex at instance creation                                                                                                                                           |     character    |     from cdm   persons    |                 |
|     date_of_birth                         |     date of birth                                                                                                                                                      |     date         |     yyyymmdd              |                 |
|     date_of_death                         |     date of death                                                                                                                                                      |     date         |     yyyymmdd              |                 |
|     study_entry_date                      |     date at which subject enters the   study, maximum(01-01-2020, date_of_birth, op_start_date) periods, and inclusion criteria (for all 01-01-2020)                   |     date         |     yyyymmdd              |                 |
|     Start_follow_up   (start_lookback)    |     study_entry_date – 365 days                                                                                                                                        |                  |                           |                 |
|     study_exit_date                       |     minimum between exit_spell_category ( overlapping   spell), date of death, end of study period, and recommended end date or date_creation  (both in cdm_source)    |     date         |     yyyymmdd              |                 |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="study_population"></a><hr />
<br>
<br>
<br>

### D3_study_population

In this table, dates of vaccination (if any) are included, as well as covariates (age, at-risk conditions) at the three times
<ul>
<li>	study entry date </li>
<li>	date vax 1 </li>
</ul>
<br>

The **unit of observation** of this table is all persons in D3_study_source_population.


|     variable                               |     Description                                                           |     format       |     vocabulary                                                |     comments                                                                                                                                                        |
|--------------------------------------------|---------------------------------------------------------------------------|------------------|---------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     person_id                              |     unique person identifier                                              |                  |     from cdm   persons                                        |                                                                                                                                                                     |
|     sex                                    |     sex   at instance creation                                            |     character    |     from cdm   persons                                        |                                                                                                                                                                     |
|     date_of_birth                          |     date   of birth                                                       |     date         |     yyyymmdd                                                  |                                                                                                                                                                     |
|     start_lookback                         |     Date of start of observation period                                   |     date         |     yyyymmdd                                                  |     Should be   1/1/2019 unless born later (includes the period for covariate assessment                                                                            |
|     study_entry_date                       |     as in D3_study_source_population                                      |     date         |     yyyymmdd                                                  |                                                                                                                                                                     |
|     study_exit_date                        |     as in D3_study_source_population                                      |     date         |     yyyymmdd                                                  |                                                                                                                                                                     |
|     date_vax1                              |     date of first COVAI-19 vaccination, if any                            |     date         |                                                               |     if the person has not been vaccinated at study_exit_date, this variable is   missing                                                                            |
|     date_vax2                              |     date of second COVID-19 vaccination, if any                           |     date         |                                                               |     if the person has not received a second dose at study_exit_date,   this variable is missing                                                                     |
|     age_at_study_entry                     |     age at study_entry_date                                               |     integer      |                                                               |                                                                                                                                                                     |
|     risk_factor _at_study_entry*           |     whether the person had risk_factor at at study_entry_date             |     binary       |     0=no     1=yes                                            |     the   variables risk factor_at_study_entry   are descrived in section 5                                                                                         |
|     immunosuppressants_at_study_entry      |     whether the person had used immunosuppressants at study_entry_date    |     binary       |     0=no     1=yes                                            |     the   variable immunosuppressant at_study_entry   is descrived in section 5                                                                                     |
|     at_risk_at_study_entry                 |     Any of the covariate diagnoses or   proxy drugs                       |     binary       |     0=no     1=yes                                            |                                                                                                                                                                     |
|     age_at_date_vax_1                      |     age at date_vax_1                                                     |     integer      |                                                               |                                                                                                                                                                     |
|     risk_factor _at_ date_vax_1            |     whether the person had risk_factor at at study_entry_date             |     binary       |     0=no     1=yes                                            |     the   variables risk factor_at_study_entry   are descrived in section 5                                                                                         |
|     immunosuppressants_at_   date_vax_1    |     whether the person had used immunosuppressants at study_entry_date    |     binary       |     0=no     1=yes                                            |     the   variable immunosuppressant at_study_entry   is descrived in section 5                                                                                     |
|     at_risk_at_ date_vax_1                 |     Any of the covariate diagnoses or   proxy drugs                       |     binary       |     0=no     1=yes                                            |                                                                                                                                                                     |
|     type_vax_1                             |     brand of vaccine 1, if any                                            |     string       |     Pfizer     Moderna     AstraZeneca     Janssen     UNK    |                                                                                                                                                                     |
|     type_vax_2                             |     brand of vaccine 2, if any                                            |     string       |     Pfizer     Moderna     AstraZeneca     Janssen     UNK    |     type_vax_2 should never be Janssen                                                                                                                              |
|     study_entry_date_vax1                  |     study entry date in the cohort vax 1                                  |     date         |                                                               |     if date_vax1    missing: NA; otherwise, date_vax1                                                                                                               |
|     study_exit_date_vax1                   |     study exit date in the cohort vax 1                                   |     date         |                                                               |     if date_vax1    missing: NA; otherwise, if date_vax2 missing: study_exit_date, otherwise: date_vax2-1                                                           |
|     study_entry_date_vax2                  |     study entry date in the cohort vax 2                                  |     date         |                                                               |     if date_vax2 missing: NA; otherwise, date_vax2                                                                                                                  |
|     study_exit_date_vax2                   |     study exit date in the cohort vax 2                                   |     date         |                                                               |     if date_vax2 missing: NA; otherwise, study_exit_date,                                                                                                           |
|     fup_days                               |     Total days   in follow- up                                            |                  |                                                               |     Study_exit_date   –study_entry_date                                                                                                                             |
|     fup_no_vax                             |     days in follow-up in the non-vaccinated cohort                        |     int          |                                                               |     days since study_entry_date to study_exit_date,   otherwise                                                                                                     |
|     fup_vax1                               |     days in follow-up in the cohort of vaccinated   with 1 dose           |     int          |                                                               |     if date_vax1    missing: NA; otherwise, days since date_vax1 to date_vax2, if date_vax2 is non missing; days since   date_vax1 to study_exit_date, otherwise    |
|     fup_vax2                               |     days in follow-up in the cohort of vaccinated   with 2 doses          |     int          |                                                               |     if date_vax2    missing: NA; otherwise, days since date_vax2 to study_exit_date                                                                                 |

<br>
* risk_factor may be equal to: cancer, diabetes, obesity, cardiovascular disease, chronic lung disease, chronic kidney disease, hiv, or sickle cell disease.

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="vaccin_cohort"></a><hr />
<br>
<br>
<br>

### D3_vaccin_cohort

**Unit of observation**: persons in D3 study_population with date_vax1 non missing.

|     variable                               |     Description                                                           |     format       |     vocabulary                                                |     comments                         |
|--------------------------------------------|---------------------------------------------------------------------------|------------------|---------------------------------------------------------------|--------------------------------------|
|     person_id                              |     unique person identifier                                              |                  |     from cdm   persons                                        |     as in D3   study_population      |
|     sex                                    |     sex   at instance creation                                            |     character    |     from cdm   persons                                        |     as in D3   study_population      |
|     date_of_birth                          |     date   of birth                                                       |     date         |     yyyymmdd                                                  |     as in D3   study_population      |
|     study_entry_date                       |     as in D3_study_source_population                                      |     date         |     yyyymmdd                                                  |     as in D3 study_population        |
|     study_exit_date                        |     as in D3_study_source_population                                      |     date         |     yyyymmdd                                                  |     as in D3 study_population        |
|     date_vax1                              |     date of first COVID-19vaccination                                     |     date         |                                                               |     as in D3 study_population        |
|     date_vax2                              |     date of second  COVID-19 vaccination, if any                          |     date         |                                                               |     as in D3 study_population        |
|     age_at_date_vax_1                      |     age   at date_vax_1                                                   |     integer      |                                                               |     as in D3 study_population        |
|     risk_factor _at_ date_vax_1            |     whether the person had risk_factor at at study_entry_date             |     binary       |     0=no     1=yes                                            |     as   in D3   study_population    |
|     immunosuppressants_at_   date_vax_1    |     whether the person had used immunosuppressants at study_entry_date    |     binary       |     0=no     1=yes                                            |     as   in D3   study_population    |
|     at_risk_at_ date_vax_1                 |     Any of the covariate diagnoses or   proxy drugs                       |     binary       |     0=no     1=yes                                            |     as   in D3   study_population    |
|     age_at_date_vax_2                      |     age at date_vax_2                                                     |     integer      |                                                               |     as in D3 study_population        |
|     type_vax_1                             |     brand of vaccine 1, if any                                            |     string       |     Pfizer     Moderna     AstraZeneca     Janssen     UNK    |     as in D3 study_population        |
|     type_vax_2                             |     brand of vaccine 2, if any                                            |     string       |     Pfizer     Moderna     AstraZeneca     Janssen     UNK    |     as in D3 study_population        |
|     study_entry_date_vax1                  |     study entry date in the cohort vax 1                                  |     date         |                                                               |     as in D3 study_population        |
|     study_exit_date_vax1                   |     study exit date in the cohort vax 1                                   |     date         |                                                               |     as in D3 study_population        |
|     study_entry_date_vax2                  |     study entry date in the cohort vax 2                                  |     date         |                                                               |     as in D3 study_population        |
|     study_exit_date_vax2                   |     study exit date in the cohort vax 2                                   |     date         |                                                               |     as in D3 study_population        |
|     fup_vax1                               |     days in follow-up in the cohort of vaccinated   with 1 dose           |     int          |                                                               |     as in D3 study_population        |
|     fup_vax2                               |     days in follow-up in the cohort of vaccinated   with 2 doses          |     int          |                                                               |     as in D3 study_population        |

*risk_factor may be equal to: cancer, diabetes, obesity, cardiovascular disease, chronic lung disease, chronic kidney disease, hiv, or sickle cell disease.

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="vaxweeks"></a><hr />
<br>
<br>
<br>

### D3_vaxweeks

**Unit of observation**: persons in D3 vaccin_cohort.

Observations: one per week since date_vax_1 to study_exit_date (including partial weeks, if any).

|     variable                |     Description                                                         |     format     |     vocabulary                                                                                                                                                                                                              |     comments                                              |
|-----------------------------|-------------------------------------------------------------------------|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
|     person_id               |     unique person   identifier                                          |                |     from cdm   persons                                                                                                                                                                                                      |                                                           |
|     start_date_of_period    |     first date of this period of   observation                          |     date       |                                                                                                                                                                                                                             |                                                           |
|     end_date_of_period      |     last date of this period of   observation, included                 |     date       |                                                                                                                                                                                                                             |                                                           |
|     dose                    |     which dose the person is exposed to   in this observation period    |     integer    |     1 =  the period of observation   is included between study_entry_date_vax1 and     study_exit_date_vax1      2 =  the period of observation   is included between study_entry_date_vax2 and     study_exit_date_vax2    |                                                           |
|     Week_                   |     Weeks since vax dose                                                |     integer    |     <1 =’0-1’     <2 >1=’1-2’     etc                                                                                                                                                                                       |     floor(study_exit_date_vax dose-date_vax dose)/7       |
|     Month                   |     Calendar Month                                                      |                |                                                                                                                                                                                                                             |                                                           |


<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="PERSONS_with_basic_exclusion_criteria"></a><hr />
<br>
<br>
<br>


## D3_PERSONS_with_basic_exclusion_criteria 
| Name                                          | Description                           | Format/Vocabulary | Comments |
|-----------------------------------------------|---------------------------------------|-------------------|----------|
| person_id                                     | All subjects in PERSONS               |                   |          |
| sex_or_birth_date_missing                     |                                       |                   |          |
| Birth_date_aabsurd                            |                                       |                   |          |
| no_observation_period                         |                                       |                   |If date is imputed this is acceptable          |
| death_before_study_entry                      |                                       |                   |          |
| no_observation_period_including_ _study_start |                                       |                   |          |


<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="Flowchart_basic"></a><hr />
<br>
<br>
<br>


## Flowchart_basic_exclusion_criteria 

|     Name                                                 |     Description    |     Format/Vocabulary                |     Comments                                                   |
|----------------------------------------------------------|--------------------|--------------------------------------|----------------------------------------------------------------|
|     A_   sex_or_birth_date_missing                       |                    |     0 = excluded     1 = included    |                                                                |
|     B_   Birth_date_aabsurd                              |                    |     0 = excluded     1 = included    |                                                                |
|     C_no_observation_period                              |                    |     0 = excluded     1 = included    |                                                                |
|     D_   death_before_study_entry                        |                    |     0 = excluded     1 = included    |                                                                |
|     E_no_observation_period_including_   _study_start    |                    |     0 = excluded     1 = included    |                                                                |
|     N                                                    |                    |                                      |     number of   persons in this combination of the criteria    |


<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="source_population_exclusion_criteria"></a><hr />
<br>
<br>
<br>

## D3_source_population_exclusion_criteria 


| Name                | Description                                | Format/Vocabulary                                                                                             | Comments                                                                                                 |
|---------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| person_id           | All subjects in D4_study_source_population |                                                                                                               |                                                                                                          |
| insufficient_run_in | Less than 365 days of lookback, at January 2020, or if they are born during 365 days of lookback. (1/1/2020- op_start_date_max)<365|  | this criterion does not apply to persons whose observation period of interest starts with the birth date |
<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="Flowchart"></a><hr />
<br>
<br>
<br>

## Flowchart_exclusion_criteria 

| Name                   | Description | Format/Vocabulary         | Comments                                             |
|------------------------|-------------|---------------------------|------------------------------------------------------|
| A_ insufficient_run_in |             | 0 = excluded 1 = included |                                                      |
| N                      |             |                           | number of person in this combination of the criteria |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="Flowchart_QC_criteria"></a><hr />
<br>
<br>
<br>

## Flowchart_QC_criteria

|     Name                                         |     Description    |     Format/Vocabulary                |     Comments                                                   |
|--------------------------------------|--------------------|-------------------------|-----------------------------------|
|  A_qc_dupl | Records with same person_id, vx_dose, date and vx_manufacturer |  0 = excluded<br/>1 = included |   |
|     B_qc_1_date    |  Missing both vx_admin_date and vx_record_date |     0 = excluded<br/>1 = included    |         |
|    C_qc_2_date   |  Date before start_COVID_vaccination_date (01_parameters_program) |  0 = excluded<br/>1 = included   |     |
|     D_qc_1_dose     |  Missing dose number  |     0 = excluded<br/>1 = included    |     |
|    E_qc_2_dose    |  Dose number greater than 2                  |     0 = excluded<br/>1 = included    |       |
|F_qc_manufacturer| Records with same person_id, vx_dose and date but different manufacturer | 0 = excluded<br/>1 = included||
|    G_qc_mult_date_for_dose | Multiple dates for the same dose number |     0 = excluded<br/>1 = included    |     |
|    H_qc_mult_dose_for_date | Multiple doses at the same date |     0 = excluded<br/>1 = included    |         |
|    I_qc_3_date|  Reverse chronological order for dose number  |     0 = excluded<br/>1 = included    |        |
|     N                                                    |        number of   persons in this combination of the criteria      |       |         |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="Flowchart_doses"></a><hr />
<br>
<br>
<br>

## Flowchart_doses

|     Name                                         |     Description    |     Format/Vocabulary                |     Comments                                                   |
|--------------------------------------|--------------------|-------------------------|-----------------------------------|
|  A_qc_dupl | Records with same person_id, vx_dose, date and vx_manufacturer |  0 = excluded<br/>1 = included |   |
|     B_qc_1_date    |  Missing both vx_admin_date and vx_record_date |     0 = excluded<br/>1 = included    |         |
|    C_qc_2_date   |  Date before start_COVID_vaccination_date (01_parameters_program) |  0 = excluded<br/>1 = included   |     |
|     D_qc_1_dose     |  Missing dose number  |     0 = excluded<br/>1 = included    |     |
|    E_qc_2_dose    |  Dose number greater than 2                  |     0 = excluded<br/>1 = included    |       |
|F_qc_manufacturer| Records with same person_id, vx_dose and date but different manufacturer | 0 = excluded<br/>1 = included||
|    G_qc_mult_date_for_dose | Multiple dates for the same dose number |     0 = excluded<br/>1 = included    |     |
|    H_qc_mult_dose_for_date | Multiple doses at the same date |     0 = excluded<br/>1 = included    |         |
|    I_qc_3_date|  Reverse chronological order for dose number  |     0 = excluded<br/>1 = included    |        |
|     J_dose_not_in_persons   |  No linkage from VACCINES to D3_Persons  | 0 = excluded<br/>1 = included   |        |
|     K_birth_date_absurd                              |                    |     0 = excluded<br/>1 = included    |                     |
|     L_no_observation_period                              |                    |     0 = excluded<br/>1 = included    |                             |
|     M_death_before_study_entry                        |                    |     0 = excluded<br/>1 = included    |                                |
|     N_no_observation_period_including_study_start    |                    |     0 = excluded<br/>1 = included    |                                |
| O_insufficient_run_in |             | 0 = excluded<br/>1 = included |                         |
| P_death_before_vax |             | 0 = excluded<br/>1 = included |                         |
| Q_exit_spell_before_vax |             | 0 = excluded<br/>1 = included |                         |
| R_study_end_before_vax |             | 0 = excluded<br/>1 = included |                         |
|     N                                                    |        number of   persons in this combination of the criteria      |       |         |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="descriptive_dataset_age_studystart"></a><hr />
<br>
<br>
<br>

## D4_descriptive_dataset_age_studystart

Descriptive of age at January 1, 2020, from all the D3 study_population.

|     Name          |     Description                                                                                                 |     Format/Vocabulary                    |     Comments    |
|-------------------|-----------------------------------------------------------------------------------------------------------------|------------------------------------------|-----------------|
|     Datasource    |                                                                                                                 |     ARS     BIFAP     CPRD     PHARMO    |                 |
|     Followup      |     Person days   of follow-up summed across all subjects in the study population   (study_exit-study_entry)    |     numeric                              |                 |
|     Age_P25       |     Age at   January 1, 2020, 25th percentile of distribution                                                   |     Numeric (in   years), no decimals    |                 |
|     Age_P50       |     Age at   January 1, 2020, 50th percentile of distribution                                                   |     Numeric (in   years), 2 decimals     |                 |
|     Age_p75       |     Age at   January 1, 2020, 75th percentile of distribution                                                   |     Numeric (in   years), 2 decimals     |                 |
|     Age_mean      |     Age at   January 1, 2020, mean of distribution                                                              |     Numeric (in   years), 2 decimals     |                 |
|     Age_min       |     Age at   January 1, 2020, minimum of distribution                                                           |     Numeric (in   years), 2 decimals     |                 |
|     Age_max       |     Age at   January 1, 2020, maximum of distribution                                                           |     Numeric (in   years), 2 decimals     |                 |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="descriptive_dataset_ageband_studystart"></a><hr />
<br>
<br>
<br>

## D4_descriptive_dataset_ageband_studystart

Counts of age bands at study entry date, for the D3_study population.

|     Name           |     Description             |     Format/Vocabulary                    |     Comments    |
|--------------------|-----------------------------|------------------------------------------|-----------------|
|     Datasource     |                             |     ARS     BIFAP     CPRD     PHARMO    |                 |
|     AgeCat_019     |     Number of   subjects    |     integer                              |                 |
|     AgeCat_2029    |     Number of   subjects    |     integer                              |                 |
|     AgeCat_3039    |     Number of   subjects    |     integer                              |                 |
|     AgeCat_4049    |     Number of   subjects    |     integer                              |                 |
|     AgeCat_5059    |     Number of   subjects    |     integer                              |                 |
|     AgeCat_6069    |     Number of   subjects    |     integer                              |                 |
|     AgeCat_7079    |     Number of   subjects    |     integer                              |                 |
|     Agecat_80+     |     Number of   subjects    |     integer                              |                 |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="descriptive_dataset_sex_studystart"></a><hr />
<br>
<br>
<br>

## D4_descriptive_dataset_sex_studystart

Counts of age bands at study entry date, for the D3_study population.

|     Name          |     Description             |     Format/Vocabulary                    |     Comments    |
|-------------------|-----------------------------|------------------------------------------|-----------------|
|     Datasource    |                             |     ARS <br> BIFAP <br> CPRD <br> PHARMO    |                 |
|     Sex_male      |     Number of   subjects    |     integer                              |                 |
|     Sex_female    |     Number of   subjects    |     integer                              |                 |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="descriptive_dataset_covariate_studystart"></a><hr />
<br>
<br>
<br>

## D4_descriptive_dataset_covariate_studystart

Occurrences of covariates at study entry date, in the D3_study population.

For each COVARIATE at 1/1/2020 in D3_study population.

|     Name                  |     Description                                            |     Format/Vocabulary                    |     Comments     |
|---------------------------|------------------------------------------------------------|------------------------------------------|------------------|
|     Datasource            |                                                            |     ARS <br> BIFAP <br> CPRD <br> PHARMO    |                  |
|     risk_factor           |     CV Cancer CLD HIV CKD Diabetes Obesity Sicklecell ;    |     integer                              |     Sum   yes    |
|     immunosuppressants    |     proxy   drug prior to date_vax1                        |     integer                              |     Sum   yes    |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="followup_fromstudystart"></a><hr />
<br>
<br>
<br>

## D4_followup_fromstudystart

From D3_study_population.

|     Name                |     Description                                                                   |     Format/Vocabulary                    |     Comments                                                                                                                |
|-------------------------|-----------------------------------------------------------------------------------|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
|     Datasource          |                                                                                   |     ARS     BIFAP     CPRD     PHARMO    |                                                                                                                             |
|     Followup_males      |     Follow_up days for males                                                      |     Numeric                              |     Days between End_fup_study-Start_fup_study for males                                                                    |
|     Followup_females    |     Follow_up days for females                                                    |     Numeric                              |     Days between End_fup_study-Start_fup_study   for females                                                                |
|     Followup_total      |     Follow_up days total population                                               |     Numeric                              |     Days between End_fup_study-Start_fup_study                                                                              |
|     Followup_0119       |     Follow_up days population 0-19 years of age at   January 1st  2020            |     Numeric                              |     Days between End_fup_study-Start_fup_study for age 0-19                                                                 |
|     Followup_2029       |     Follow_up days population 20-29 years of age at   January 1st  2020           |     Numeric                              |     Days between End_fup_study-Start_fup_study for age 20-29                                                                |
|     Followup_3039       |     Follow_up days population 30-39 years of age at   January 1st  2020           |     Numeric                              |     Days between End_fup_study-Start_fup_study for age 30-39                                                                |
|     Followup_4049       |     Follow_up days population 40-49 years of age at   January 1st  2020           |     Numeric                              |     Days between End_fup_study-Start_fup_study for age 40-49                                                                |
|     Followup_5059       |     Follow_up days population 50-59 years of age at   January 1st  2020           |     Numeric                              |     Days between End_fup_study-Start_fup_study for age 50-59                                                                |
|     Followup_6069       |     Follow_up days population 60-69 years of age at   January 1st  2020           |     Numeric                              |     Days between End_fup_study-Start_fup_study for age 60-69                                                                |
|     Followup_7079       |     Follow_up days population 70-79 years of age at   January 1st  2020           |     Numeric                              |     Days between End_fup_study-Start_fup_study for age 70-79                                                                |
|     Followup_80         |     Follow_up days population 80 years of age and older   at January 1st  2020    |     Numeric                              |     Days between End_fup_study-Start_fup_study for age 80 and older                                                         |
|     Followup_2020       |     Follow_up days population all ages in 2020                                    |     Numeric                              |     Days between 31-12-2020- Start_fup_study for   End_fup_study>1-1-2021     Or otherwise End_fup_study-Start_fup_study    |
|     Followup_2021       |     Follow_up days population all ages in 2020                                    |     Numeric                              |     Days between End_fup_study=01-01-2021 for end_fup_study >1-1-2021                                                       |



<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="descriptive_dataset_age_vax1"></a><hr />
<br>
<br>
<br>

## D4_descriptive_dataset_age_vax1

Descriptive of age at study_entry_date for all the D3_Vaccin_cohort.

|     Name             |     Description                                                                                                |     Format/Vocabulary                                                                                                                                                               |     Comments    |
|----------------------|----------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|
|     Datasource       |                                                                                                                |     ARS     BIFAP     CPRD     PHARMO                                                                                                                                               |                 |
|     Vax_dose1        |     Type vaccine   dose 1                                                                                      |     Pfizer     Moderna     AstraZeneca     Janssen     UNK                                                                                                                          |                 |
|     Month_vax1       |     Month of   date_vax1                                                                                       |     12=dec 2020 <br> 1=jan 2021 <br> 2=Feb 2021<br> 3=March 2021<br> 4=APRIL 2021<br> 5=MAY 2021<br> 6=JUNE 2021<br> 7=JULY 2021<br> 8=AUGUST 2021<br> 9=SEPT 2021<br> 10=OKT 2021    |                 |
|     Followup_vax1    |     Person days   of follow-up summed across all subjects in the study population from date_vax1 UNTIL VAX2    |     Integer                                                                                                                                                                         |                 |
|     Age_P25          |     Age at   date_vax1 25th percentile of distribution                                                         |     Integer                                                                                                                                                                         |                 |
|     Age_P50          |     Age at   date_vax1, 50th percentile of distribution                                                        |     Integer                                                                                                                                                                         |                 |
|     Age_p75          |     Age at   date_vax175th percentile of distribution                                                          |     Integer                                                                                                                                                                         |                 |
|     Age_mean         |     Age at   date_vax1, mean of distribution                                                                   |     Integer                                                                                                                                                                         |                 |
|     Age_min          |     Age at   date_vax1, minimum of distribution                                                                |     Integer                                                                                                                                                                         |                 |
|     Age_max          |     Age at   date_vax1, maximum of distribution                                                                |     Integer                                                                                                                                                                         |                 |


<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="descriptive_dataset_ageband_vax"></a><hr />
<br>
<br>
<br>

## D4_descriptive_dataset_ageband_vax

Counts of age bands at study_entry_date, for the D3_Vaccin_cohort.

|     Name           |     Description                                              |     Format/Vocabulary                                         |     Comments    |
|--------------------|--------------------------------------------------------------|---------------------------------------------------------------|-----------------|
|     Datasource     |                                                              |     ARS <br> BIFAP <br> CPRD <br> PHARMO                         |                 |
|     Type_vax1      |     Type vaccine   dose 1                                    |     Pfizer <br> Moderna <br> AstraZeneca <br> Janssen <br> UNK    |                 |
|     AgeCat_019     |     Number of   subjects start vaccination age_vax1 0-19     |     Integer                                                   |                 |
|     AgeCat_2029    |     Number of   subjects start vaccination age_vax1 20-29    |     Integer                                                   |                 |
|     AgeCat_3039    |     Number of   subjects start vaccination age_vax1 30-39    |     Integer                                                   |                 |
|     AgeCat_4049    |     Number of   subjects start vaccination age_vax1 40-49    |     Integer                                                   |                 |
|     AgeCat_5059    |     Number of   subjects start vaccination age_vax1 50-59    |     Integer                                                   |                 |
|     AgeCat_6069    |     Number of   subjects start vaccination age_vax1 60-69    |     Integer                                                   |                 |
|     AgeCat_7079    |     Number of   subjects start vaccination age_vax1 70-79    |     Integer                                                   |                 |
|     Agecat_80+     |     Number of subjects   start vaccination age_vax1 80+      |     Integer                                                   |                 |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="descriptive_dataset_sex_vaccination"></a><hr />
<br>
<br>
<br>

## D4_descriptive_dataset_sex_vaccination

Counts of age bands at January 1, 2020, for the D3_study population.

|     Name          |     Description              |     Format/Vocabulary                                         |     Comments    |
|-------------------|------------------------------|---------------------------------------------------------------|-----------------|
|     Datasource    |                              |     ARS <br> BIFAP <br> CPRD <br> PHARMO                         |                 |
|     Type_vax1     |     Type vaccine   dose 1    |     Pfizer <br> Moderna <br> AstraZeneca <br> Janssen <br> UNK    |                 |
|     Sex_male      |     Number of   subjects     |     Number,   integer                                         |                 |
|     Sex_female    |     Number of   subjects     |     Number,   integer                                         |                 |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="descriptive_dataset_covariate_vax"></a><hr />
<br>
<br>
<br>

## D4_descriptive_dataset_covariate_vax

Occurrences of covariates at start vaccination, FROM D3_vaccin_cohort.

|     Name                  |     Description                                              |     Format/Vocabulary                                         |     Comments    |
|---------------------------|--------------------------------------------------------------|---------------------------------------------------------------|-----------------|
|     Datasource            |                                                              |     ARS <br> BIFAP <br> CPRD <br> PHARMO                         |                 |
|     Type_vax1             |     Type vaccine dose 1                                      |     Pfizer <br> Moderna <br> AstraZeneca <br> Janssen <br> UNK    |                 |
|     risk_factor           |     CV Cancer CLD HIV CKD Diabetes Obesity   Sicklecell ;    |     integer                                                   |     Sum yes     |
|     immunosuppressants    |     proxy drug prior to date_vax1                            |     integer                                                   |     Sum yes     |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="followup_from_vax"></a><hr />
<br>
<br>
<br>

## D4_followup_from_vax

D3_vaccin_cohort.

|     Name                |     Description                                                                   |     Format/Vocabulary                    |     Comments                                            |
|-------------------------|-----------------------------------------------------------------------------------|------------------------------------------|---------------------------------------------------------|
|     Datasource          |                                                                                   |     ARS<br> BIFAP<br> CPRD<br> PHARMO    |                                                         |
|     Followup_males      |     Follow_up   days for males from date_vax1 to vax2                             |     Numeric                              |     Days between date_vax2-date_vax1   for males        |
|     Followup_males      |     Follow_up days for males from date_vax2                                       |                                          |     Days from vax2                                      |
|     Followup_females    |     Follow_up   days for females from date_vax1 to vax2                           |     Numeric                              |     Days between date_vax2-date_vax1   for females      |
|     Followup_females    |     Follow_up days   for females from date_vax2                                   |     Numeric                              |     Days from vax2                                      |
|     Followup_total      |     Follow_up   days total population from date_vax1 to vax2                      |     Numeric                              |     Days between date_vax2-date_vax1                    |
|     Followup_total      |     Follow_up   days total population from   date_vax2                            |     Numeric                              |     Days from vax2                                      |
|     Followup_0119       |     Follow_up days population 0-19 years of age at   January 1st  2020            |     Numeric                              |     Days between date_vax2-date_vax1 age 0-19           |
|     Followup_2029       |     Follow_up days population 20-29 years of age at   January 1st  2020           |     Numeric                              |     Days between date_vax2-date_vax1 age 20-29          |
|     Followup_3039       |     Follow_up days population 30-39 years of age at   January 1st  2020           |     Numeric                              |     Days between date_vax2-date_vax1age 30-39           |
|     Followup_4049       |     Follow_up days population 40-49 years of age at   January 1st  2020           |     Numeric                              |     Days between date_vax2-date_vax1age 40-49           |
|     Followup_5059       |     Follow_up days population 50-59 years of age at   January 1st  2020           |     Numeric                              |     Days between date_vax2-date_vax1 age 50-59          |
|     Followup_6069       |     Follow_up days population 60-69 years of age at   January 1st  2020           |     Numeric                              |     Days between date_vax2-date_vax1 age 60-69          |
|     Followup_7079       |     Follow_up days population 70-79 years of age at   January 1st  2020           |     Numeric                              |     Days between date_vax2-date_vax1age 70-79           |
|     Followup_80         |     Follow_up days population 80 years of age and older   at January 1st  2020    |     Numeric                              |     Days between date_vax2-date_vax1age 80 and older    |
|     Followup_0119       |     Follow_up days population 0-19 years of age at   January 1st  2020            |     Numeric                              |     Days from   vax2age   0-19                          |
|     Followup_2029       |     Follow_up days population 20-29 years of age at   January 1st  2020           |     Numeric                              |     Days from   vax2age   20-29                         |
|     Followup_3039       |     Follow_up days population 30-39 years of age at   January 1st  2020           |     Numeric                              |     Days from   vax2age   30-39                         |
|     Followup_4049       |     Follow_up days population 40-49 years of age at   January 1st  2020           |     Numeric                              |     Days from   vax2age   40-49                         |
|     Followup_5059       |     Follow_up days population 50-59 years of age at   January 1st  2020           |     Numeric                              |     Days from   vax2age   50-59                         |
|     Followup_6069       |     Follow_up days population 60-69 years of age at   January 1st  2020           |     Numeric                              |     Days from   vax2age   60-69                         |
|     Followup_7079       |     Follow_up days population 70-79 years of age at   January 1st  2020           |     Numeric                              |     Days from   vax2age   70-79                         |
|     Followup_80         |     Follow_up days population 80 years of age and older   at January 1st  2020    |     Numeric                              |     Days from   vax2age   80 and older                  |


<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="doses_weeks"></a><hr />
<br>
<br>
<br>

## D4_doses_weeks

From D3_vaxweeks.

Fully stratified table by datasource, year, weeknumber, birthcat, sex, at_risk, dose, type_vax1, type_vax2,  with sum of persons and sum of doses 
Risk factors measured at date of first vaccination.

| Name                | Description         | Format/Vocabulary                                                                             | Comments |
|---------------------|---------------------|-----------------------------------------------------------------------------------------------|----------|
| Datasource          |                     | ARS <br> BIFAP <br> CPRD <br> PHARMO                                                          |          |
| year                |                     | 2020, 2021                                                                                    |          |
| Week number         |                     | "01-01-2020" ,    "08-01-2020", …                                                             |          |
| Birthcohort persons |                     | <1940 <br> 1940-1949 <br> 1950-1959<br>  1960-1969 <br> 1970-1979 <br>   1980-1989<br>  1990+ |          |
| Sex                 |                     | 0 = Female <br> 1 =  Male                                                                     |          |
| At_Risk             |                     | 0 = no <br> 1 = yes                                                                           |          |
| Dose                | dose number         | 0= no dose <br> 1=dose1	<br> 2=dose2 <br> UNK=unknown                                       |          |
| Type_vax1           | Type vaccine dose 1 | Pfizer<br> Moderna<br> AZ<br> Janssen<br> Unknown                                             |          |
| Type_vax2           | Type vaccine dose 2 | Pfizer<br> Moderna<br> AZ<br> Janssen<br> Unknown                                             |          |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="table_QC_dose_derived"></a><hr />
<br>
<br>
<br>

## table_QC_dose_derived

|     Name                                         |     Description    |     Format/Vocabulary                |     Comments                                                   |
|--------------------------------------|--------------------|-------------------------|-----------------------------------|
|  Datasource | Datasource of the data |    |   |
|     N or % |  Integer or percentage w.r.t. total  |       |         |
|    Number of doses   |  Total number of doses   |   |     |
|     Missing first doses |  Missing -> Derived Dose 1 |        |     |
|    Missing second doses |  Missing -> Derived Dose 2 |      |       |
|    Discordant first to second | Dose 1 -> Derived Dose 2 |      |       |
|    Discordant second to first | Dose 2 -> Derived Dose 1 |      |     |
|    Concordant first doses| Dose 1 -> Derived Dose 1 |      |         |
|    Concordant second doses |  Dose 2 -> Derived Dose 2 |      |        |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="distance_doses"></a><hr />
<br>
<br>
<br>

## D4_distance_doses

Use D3_vaccin_cohort.

|     Name                         |     Description                                                                                                                                                                                 |     Format/Vocabulary                    |     Comments    |
|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------|-----------------|
|     Datasource                   |                                                                                                                                                                                                 |     ARS     BIFAP     CPRD     PHARMO    |                 |
|     Distance_P25_Pfizer1_2       |     Distance   between 1st and second dose (date_vax2_date_vax1) for   typ_vax1=pfizer and type_vax2 Pfizer     for not   empty(date_vax2) and  25th   percentile of distribution               |     Integer                              |                 |
|     Distance_P50_Pfizer1_2       |     Distance   between 1st and second dose (date_vax2_date_vax1) for   typ_vax1=pfizer and type_vax2 Pfizer     for not   empty(date_vax2) and  50th   percentile of distribution               |     Integer                              |                 |
|     Distance_P75_   Pfizer1_2    |     Distance   between 1st and second dose (date_vax2_date_vax1) for   typ_vax1=pfizer and type_vax2 Pfizer     for not   empty(date_vax2) and  75th   percentile of distribution               |     Integer                              |                 |
|     Distance_P25_Moderna1_2      |     Distance   between 1st and second dose (date_vax2_date_vax1) for   typ_vax1=Moderna and type_vax2 Moderna     for not   empty(date_vax2) and  25th   percentile of distribution             |     Integer                              |                 |
|     Distance_P50_Moderna1_2      |     Distance   between 1st and second dose (date_vax2_date_vax1) for   typ_vax1=Moderna and type_vax2 Moderna     for not   empty(date_vax2) and  50th   percentile of distribution             |     Integer                              |                 |
|     Distance_P75_Moderna1_2      |     Distance   between 1st and second dose (date_vax2_date_vax1) for typ_vax1=Moderna   and type_vax2 Moderna     for not   empty(date_vax2) and  75th   percentile of distribution             |     Integer                              |                 |
|     Distance_P25_AZ_2            |     Distance   between 1st and second dose (date_vax2_date_vax1) for   typ_vax1=Astrazeneca and type_vax2 Astrazeneca     for not   empty(date_vax2) and  25th   percentile of distribution     |     Integer                              |                 |
|     Distance_P50_AZ_1            |     Distance   between 1st and second dose (date_vax2_date_vax1) for typ_vax1=   Astrazeneca and type_vax2 Astrazeneca     for not   empty(date_vax2) and  50th   percentile of distribution    |     Integer                              |                 |
|     Distance_P75_AZ_1            |     Distance   between 1st and second dose (date_vax2_date_vax1) for typ_vax1=   Astrazeneca and type_vax2 Astrazeneca     for not   empty(date_vax2) and  75th   percentile of distribution    |     Integer                              |                 |



<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="counts_in_CDMinstance"></a><hr />
<br>
<br>
<br>

## code_counts_in_CDMinstance

Based on population in PERSONS. This table allows inspecting the specific code associated to study variables defined in the CDM instance.

|     Conceptset    |     Code    |     Coding system                                 |     Meaning     |     Count_n    |
|-------------------|-------------|---------------------------------------------------|-----------------|----------------|
|                   |             |     ICD9CM, ICD10CM,   Read, SNOMED, ICPC, ATC    |                 |                |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="counts_in_study_population"></a><hr />
<br>
<br>
<br>

## code_counts_in_study_population_OUTCOME_YYYY

Based on population in D3_study_population, only count first events. This table allows inspecting the specific diagnostic codes associated to observed occurrences of the outcome.

|     AESI    |     Code    |     Coding system                            |     Meaning of_event    |     Count_n    |
|-------------|-------------|----------------------------------------------|-------------------------|----------------|
|             |             |     ICD9CM, ICD10CM,   Read, SNOMED, ICPC    |                         |                |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="all_components"></a><hr />
<br>
<br>
<br>

## all_components_OUTCOME

In this table, all combinations of narrow and meaning in the study population are observed. This allows quatifying to which extent each data bank contributes to the ascertainment of the outcome.

|     possible_meaning1    |     possible_meaning2    |     …    |     narrow_meaning1    |     narrow_meaning2    |          |     todrop    |     N          |
|--------------------------|--------------------------|----------|------------------------|------------------------|----------|---------------|----------------|
|     0                    |     0                    |     0    |     0                  |     0                  |          |     0         |     3568303    |
|     1                    |     0                    |     0    |     0                  |     0                  |          |     0         |     45         |
|     1                    |     1                    |     0    |     0                  |     0                  |          |     0         |     3          |




<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="D4_IR_benefit_fup"></a><hr />
<br>
<br>
<br>

## D4_IR_benefit_fup

| Name                 | Description                                      | Format/Vocabulary                                                                                                      | Comments |
|----------------------|--------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|----------|
| Dose                 |                                                  | 0 = no dose  <br> 1= dose 1   <br> 2= dose 2                                                                           |          |
| sex                  |                                                  | 0 = Female <br> 1 =  Male                                                                                              |          |
| Birthcohort_persons  |                                                  | <1940 <br> 1940-1949   <br> 1950-1959<br>    1960-1969 <br> 1970-1979 <br> 1980-1989<br>  1990+ <br> all_birth_cohorts |          |
| type_vax             | type of vaccine                                  | Pfizer <br> Moderna <br> AstraZeneca                                                                                   |          |
| week_fup             | weeks of follow up                               | integer                                                                                                                |          |
| IR_COVID_L1plus      | incidence rate                                   | float                                                                                                                  |      L1 = any recording of COVID-19    |
| lb_COVID_L1plus      | lower 95%   confidence interval bound for the IR | float                                                                                                                  |   L1 = any recording of COVID-19       |
| ub_COVID_L1plus      | upper 95%   confidence interval bound for the IR | float                                                                                                                  |      L1 = any recording of COVID-19    |
| IR_COVID_L2plus      | incidence rate                                   | float                                                                                                                  |     L2 = any recording in COVID - registry     |
| lb_COVID_L2plus      | lower 95% confidence interval bound for the IR   | float                                                                                                                  |     L2 = any recording in COVID - registry     |
| ub_COVID_L2plus      | upper 95% confidence interval bound for the IR   | float                                                                                                                  |     L2 = any recording in COVID - registry     |
| IR_COVID_L3plus      | incidence rate                                   | float                                                                                                                  |L3 = hospitalisation for COVID-19|
| lb_COVID_L3plus      | lower 95% confidence interval bound for the IR   | float                                                                                                                  |      L3 = hospitalisation for COVID-19    |
| ub_COVID_L3plus      | upper 95%   confidence interval bound for the IR | float                                                                                                                  |     L3 = hospitalisation for COVID-19     |
| IR_COVID_L4plus      | incidence rate                                   | float                                                                                                                  |L4 = death due to COVID-19 |
| lb_COVID_L4plus      | lower 95% confidence interval bound for the IR   | float                                                                                                                  |      L4 = death due to COVID-19 |
| ub_COVID_L4plus      | upper 95% confidence interval bound for the IR   | float                                                                                                                  |     L4 = death due to COVID-19     |

<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="D4_IR_benefit_week"></a><hr />
<br>
<br>
<br>

## D4_IR_benefit_week


| Name                 | Description                                      | Format/Vocabulary                                                                                                      | Comments |
|----------------------|--------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|----------|
| Dose                 |                                                  | 0 = no dose  <br> 1= dose 1   <br> 2= dose 2                                                                           |          |
| sex                  |                                                  | 0 = Female <br> 1 =  Male                                                                                              |          |
| Birthcohort_persons  |                                                  | <1940 <br> 1940-1949   <br> 1950-1959<br>    1960-1969 <br> 1970-1979 <br> 1980-1989<br>  1990+ <br> all_birth_cohorts |          |
| type_vax             | type of vaccine                                  | Pfizer <br> Moderna <br> AstraZeneca                                                                                   |          |
| week                 |                                                  | date                                                                                                                   |          |
| IR_COVID_L1plus      | incidence rate                                   | float                                                                                                                  |   L1 = any recording of COVID-19       |
| lb_COVID_L1plus      | lower 95%   confidence interval bound for the IR | float                                                                                                                  |    L1 = any recording of COVID-19      |
| ub_COVID_L1plus      | upper 95%   confidence interval bound for the IR | float                                                                                                                  |     L1 = any recording of COVID-19     |
| IR_COVID_L2plus      | incidence rate                                   | float                                                                                                                  |     L2 = any recording in COVID - registry     |
| lb_COVID_L2plus      | lower 95% confidence interval bound for the IR   | float                                                                                                                  |    L2 = any recording in COVID - registry      |
| ub_COVID_L2plus      | upper 95% confidence interval bound for the IR   | float                                                                                                                  |     L2 = any recording in COVID - registry     |
| IR_COVID_L3plus      | incidence rate                                   | float                                                                                                                  |     L3 = hospitalisation for COVID-19     |
| lb_COVID_L3plus      | lower 95% confidence interval bound for the IR   | float                                                                                                                  |     L3 = hospitalisation for COVID-19     |
| ub_COVID_L3plus      | upper 95%   confidence interval bound for the IR | float                                                                                                                  |     L3 = hospitalisation for COVID-19     |
| IR_COVID_L4plus      | incidence rate                                   | float                                                                                                                  |     L4 = death due to COVID-19     |
| lb_COVID_L4plus      | lower 95% confidence interval bound for the IR   | float                                                                                                                  |     L4 = death due to COVID-19     |
| ub_COVID_L4plus      | upper 95% confidence interval bound for the IR   | float                                                                                                                  |      L4 = death due to COVID-19    |



<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="D4_persontime_benefit_week"></a><hr />
<br>
<br>
<br>

## D4_persontime_benefit_week



| Name                     | Description     | Format/Vocabulary                                                                                                      | Comments |
|--------------------------|-----------------|------------------------------------------------------------------------------------------------------------------------|----------|
| sex                      |                 | 0 = Female <br> 1 =  Male                                                                                              |          |
| Birthcohort_persons      |                 | <1940 <br> 1940-1949   <br> 1950-1959<br>    1960-1969 <br> 1970-1979 <br> 1980-1989<br>  1990+ <br> all_birth_cohorts |          |
| Dose                     |                 | 0 = no dose  <br> 1= dose 1 <br> 2= dose 2                                                                             |          |
| type_vax                 | type of vaccine | Pfizer <br> Moderna <br>   AstraZeneca                                                                                 |          |
| week                     |                 | date                                                                                                                   |          |
| Persontime               |                 | integer                                                                                                                |          |
| Persontime_COVID_L1plus  |                 | integer                                                                                                                |     L1 = any recording of COVID-19     |
| Persontime_COVID_L2plus  |                 | integer                                                                                                                |     L2 = any recording in COVID - registry     |
| Persontime_COVID_L3plus  |                 | integer                                                                                                                |       L3 = hospitalisation for COVID-19    |
| Persontime_COVID_L4plus  |                 | integer                                                                                                                |     L4 = death due to COVID-19     |
| COVID_L1plus_b           |                 | integer                                                                                                                |      L1 = any recording of COVID-19    |
| COVID_L2plus_b           |                 | integer                                                                                                                |L2 = any recording in COVID - registry|
| COVID_L3plus_b           |                 | integer                                                                                                                |L3 = hospitalisation for COVID-19 |
| COVID_L4plus_b           |                 | integer                                                                                                                |      L4 = death due to COVID-19    |









<a href="#list"> Back to list </a>
<br>
<br>
<br>
<a name="D4_persontime_benefit_year"></a><hr />
<br>
<br>
<br>

## D4_persontime_benefit_year
| Name                     | Description     | Format/Vocabulary                                                                                                      | Comments |
|--------------------------|-----------------|------------------------------------------------------------------------------------------------------------------------|----------|
| sex                      |                 | 0 = Female <br> 1 =  Male                                                                                              |          |
| Birthcohort_persons      |                 | <1940 <br> 1940-1949   <br> 1950-1959<br>    1960-1969 <br> 1970-1979 <br> 1980-1989<br>  1990+ <br> all_birth_cohorts |          |
| type_vax                 | type of vaccine | Pfizer <br> Moderna <br>   AstraZeneca                                                                                 |          |
| week_fup                 |                 | integer                                                                                                                |          |
| Persontime               |                 | integer                                                                                                                |          |
| Persontime_COVID_L1plus  |                 | integer                                                                                                                |   L1 = any recording of COVID-19        |
| Persontime_COVID_L2plus  |                 | integer                                                                                                                |L2 = any recording in COVID - registry|
| Persontime_COVID_L3plus  |                 | integer                                                                                                                |L3 = hospitalisation for COVID-19|
| Persontime_COVID_L4plus  |                 | integer                                                                                                                |L4 = death due to COVID-19|
| COVID_L1plus_b           |                 | integer                                                                                                                |       L1 = any recording of COVID-19    |
| COVID_L2plus_b           |                 | integer                                                                                                                |L2 = any recording in COVID - registry|
| COVID_L3plus_b           |                 | integer                                                                                                                |L3 = hospitalisation for COVID-19|
| COVID_L4plus_b           |                 | integer                                                                                                                |L4 = death due to COVID-19|

<a href="#list"> Back to list </a>


