# 01 RETRIEVE RECORDS FROM CDM


## [step 01_1]: create conceptset datasets (T2.1)
 **input**: VACCINES

**parameters** : concept_sets_of_our_study, ECVM_CDM_tables, ECVM_CDM_codvar, ECVM_CDM_datevar, concept_set_domains, concept_set_domains, concept_set_codes_our_study. 

 **output**: concept set datasets, one per concept set, named after the concept set itself   (data model: it is a sequence of records from multiple tables of the Common Data Model) 

In this step the function [CreateConceptSetDatasets](https://github.com/ARS-toscana/CreateConceptSetDatasets) is used. The set of input tables are inspected and a group of datasets is created, each corresponding to a concept set. 
Each dataset contains the records of the input tables that match the corresponding concept set codes.

## [step 01_2]: create spells (T2.1)
 **input**: OBSERVATION_PERIODS

**parameters**: study_end, this_datasource_has_subpopulations, op_meanings_list_per_set, op_meaning_sets, subpopulations, op_meaning_sets_in_subpopulations

 **output**:  D3_output_spells_category , output_spells_category_meaning_set (only if the datasource has subpopulations)

In this step the function [CreateSpells](https://github.com/ARS-toscana/CreateSpells) is used. It takes as input a dataset with multiple time windows per unit of observation (OBSERVATION_PERIODS). The output is a datasetof <i>spells</i>, i.e., disjoint periods of time.

# 02 QUALITY CHECK FOR DOSES

## [step 02_1]: create quality check criteria (T2)

**input**: concept set datasets

**parameters** : concept_set_domains, study_years

 **output**: D3_concepts_QC_criteria

## [step 02_2]: apply quality check criteria (T3)

**input**: D3_concepts_QC_criteria, 

**parameters** : concept_set_domains, study_years, thisdatasource

 **output**: Flowchart_QC_criteria, selected_doses

# 03 CREATE EXCLUSION CRITERIA

## [step 03_1]: create exclusion criteria (T2)

  **input**: PERSONS, OBSERVATION_PERIODS, D3_output_spells_category

  **parameters** : study_start, study_end, this_datasource_has_subpopulations

 **output**: D3_selection_criteria_doses

## [step 03_2]: create exclusion criteria (T2)

  **input**: D3_selection_criteria_doses, D3_concepts_QC_criteria, output_spells_category

  **parameters** : study_end

 **output**: persons_doses

# 04 APPLY EXCLUSION CRITERIA

## [step 04_1]: apply exclusion criteria (T3)

  **input**: D3_selection_criteria_doses

  **parameters** : this_datasource_has_subpopulations, subpopulations,

  **output**: Flowchart_exclusion_criteria,  D4_study_population (data model), D4_study_source_population

  **output parameters**: subpopulations_non_empty

In this step the function CreateFlowchart is used: the selection criteria are applied and the study population is selected. A flowchart is created as a byproduct.

## [step 04_2]: apply quality checks exclusion criteria (T3)

  **input**: persons_doses

  **parameters** : this_datasource_has_subpopulations, subpopulations,

  **output**: Flowchart_doses, HTML_flowchart_doses

In this step the function CreateFlowchart is used: the selection criteria are applied and the study population is selected. A flowchart is created as a byproduct.

# 05 CREATE D3 FOR DOSES AND COVERAGE

## [step 05]: create D3 datasets(T2)
  **input**: D4_study_population, selected_doses

  **parameters**: thisdatasource

  **output**: D3_study_population, D3_Vaccin_cohort, D3_studyweeks, D3_vaxweeks

# 06 CREATE D4 FOR DOSES AND COVERAGE

## [step 06_1]: create D4_doses_weeks (T3)
  **input**: D3_studyweeks

  **output**: D4_doses_weeks

## [step 06_2]: create dashboard tables (T3)
  **input**: D3_vaxweeks, D3_Vaccin_cohort, D4_study_source_population

  **output**: DOSES_BIRTHCOHORTS, COVERAGE_BIRTHCOHORTS, HTML_DOSES_BIRTHCOHORTS_description, HTML_COVERAGE_BIRTHCOHORTS_description

## [step 06_3]: create descriptive tables (T3)
  **input**: D3_study_population, D3_Vaccin_cohort

  **output**: D4_descriptive_dataset_age_studystart, D4_descriptive_dataset_ageband_studystart, D4_descriptive_dataset_sex_studystart, D4_followup_fromstudystart, D4_descriptive_dataset_age_vax1, D4_descriptive_dataset_ageband_vax, D4_descriptive_dataset_sex_vaccination, D4_followup_from_vax, D4_distance_doses

