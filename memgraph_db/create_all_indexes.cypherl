// ============================================================================
// MEMGRAPH INDEX CREATION SCRIPT
// ============================================================================
// This script when run through the prefect pipeline "daap-db-index-creation"
// creates all indexes for the CCDI DCC memgraph instance.
//
// Includes all edge indexes, label indexes, and label+property indexes
// ============================================================================

// ----------------------------------------------------------------------------
// EDGE INDEXES (Relationship Type Indexes)
// ----------------------------------------------------------------------------

CREATE EDGE INDEX ON :of_cell_line;
CREATE EDGE INDEX ON :of_consent_group;
CREATE EDGE INDEX ON :of_diagnosis;
CREATE EDGE INDEX ON :of_participant;
CREATE EDGE INDEX ON :of_pathology_file;
CREATE EDGE INDEX ON :of_sample;
CREATE EDGE INDEX ON :of_sequencing_file;

// ----------------------------------------------------------------------------
// LABEL INDEXES (Node Type Indexes)
// ----------------------------------------------------------------------------

CREATE INDEX ON :cell_line;
CREATE INDEX ON :consent_group;
CREATE INDEX ON :diagnosis;
CREATE INDEX ON :participant;
CREATE INDEX ON :pathology_file;
CREATE INDEX ON :sample;
CREATE INDEX ON :sequencing_file;
CREATE INDEX ON :study;
CREATE INDEX ON :treatment_response;

// ----------------------------------------------------------------------------
// LABEL + PROPERTY INDEXES
// ----------------------------------------------------------------------------

// Cell line indexes
CREATE INDEX ON :cell_line(cell_line_id);
CREATE INDEX ON :cell_line(guid);

// Consent group indexes
CREATE INDEX ON :consent_group(consent_group_id);
CREATE INDEX ON :consent_group(guid);

// Diagnosis indexes
CREATE INDEX ON :diagnosis(diagnosis);
CREATE INDEX ON :diagnosis(disease_phase);
CREATE INDEX ON :diagnosis(guid);
CREATE INDEX ON :diagnosis(tumor_grade);

// Participant indexes
CREATE INDEX ON :participant(guid);
CREATE INDEX ON :participant(participant_id);
CREATE INDEX ON :participant(race);
CREATE INDEX ON :participant(sex_at_birth);

// Pathology file indexes
CREATE INDEX ON :pathology_file(fixation_embedding_method);
CREATE INDEX ON :pathology_file(guid);

// Sample indexes
CREATE INDEX ON :sample(anatomic_site);
CREATE INDEX ON :sample(guid);
CREATE INDEX ON :sample(sample_id);

// Sequencing file indexes
CREATE INDEX ON :sequencing_file(file_type);
CREATE INDEX ON :sequencing_file(guid);
CREATE INDEX ON :sequencing_file(library_selection);
CREATE INDEX ON :sequencing_file(library_source_material);
CREATE INDEX ON :sequencing_file(library_source_molecule);
CREATE INDEX ON :sequencing_file(library_strategy);

// Study indexes
CREATE INDEX ON :study(guid);
CREATE INDEX ON :study(study_id);

// Study-related indexes
CREATE INDEX ON :study_admin(guid);
CREATE INDEX ON :study_arm(guid);
CREATE INDEX ON :study_funding(guid);
CREATE INDEX ON :study_personnel(guid);

// Survival indexes
CREATE INDEX ON :survival(guid);
CREATE INDEX ON :survival(last_known_survival_status);

// File indexes
CREATE INDEX ON :clinical_measure_file(dcf_indexd_guid);
CREATE INDEX ON :cytogenomic_file(dcf_indexd_guid);
CREATE INDEX ON :methylation_array_file(dcf_indexd_guid);
CREATE INDEX ON :pathology_file(dcf_indexd_guid);
CREATE INDEX ON :radiology_file(dcf_indexd_guid);
CREATE INDEX ON :generic_file(dcf_indexd_guid);
CREATE INDEX ON :sequencing_file(dcf_indexd_guid);

// Other entity indexes
CREATE INDEX ON :clinical_measure_file(guid);
CREATE INDEX ON :cytogenomic_file(guid);
CREATE INDEX ON :exposure(guid);
CREATE INDEX ON :family_relationship(guid);
CREATE INDEX ON :generic_file(guid);
CREATE INDEX ON :genetic_analysis(guid);
CREATE INDEX ON :laboratory_test(guid);
CREATE INDEX ON :medical_history(guid);
CREATE INDEX ON :methylation_array_file(guid);
CREATE INDEX ON :pdx(guid);
CREATE INDEX ON :publication(guid);
CREATE INDEX ON :radiology_file(guid);
CREATE INDEX ON :synonym(guid);
CREATE INDEX ON :treatment_chemotherapy(guid);
CREATE INDEX ON :treatment_radiation(guid);
CREATE INDEX ON :treatment_surgery(guid);
CREATE INDEX ON :treatment_other(guid);
CREATE INDEX ON :treatment_response(guid);
