# Global Medical Education — Mock Data Dictionary

## programs.csv
- program_id (text): Unique program identifier
- title (text): Program title
- program_type (text): Webinar | Self-paced eLearning | Workshop | Certification Course | Virtual Symposium
- specialty (text): Clinical specialty focus
- region (text): Primary delivery region
- launch_date (date): Program launch date
- status (text): Active | Completed | Archived | Planned
- owner (text): Internal MedEd team owner

## learners.csv
- learner_id (text): Unique learner identifier
- display_name (text): Pseudonymized learner name
- role (text): Physician | Nurse | Pharmacist | Medical Student | Allied Health | Administrator
- specialty (text): Learner's stated specialty
- country (text): Country
- region (text): Region grouping
- years_experience (int): Years of professional experience

## enrollments.csv
- enrollment_id (text): Unique enrollment record
- learner_id (text): FK -> learners.learner_id
- program_id (text): FK -> programs.program_id
- registered_date (date): Date learner registered
- attended (int/bool): 1 if attended
- completed (int/bool): 1 if completed
- completion_date (date): Date completed (blank if not completed)
- time_spent_minutes (int): Total time spent by learner

## assessments.csv
- assessment_id (text): Unique assessment record
- enrollment_id (text): FK -> enrollments.enrollment_id
- pre_score (int, 0–100): Knowledge check before
- post_score (int, 0–100): Knowledge check after

## surveys.csv
- survey_id (text): Unique survey record
- enrollment_id (text): FK -> enrollments.enrollment_id
- satisfaction_score_1to5 (int): Likert score 1–5
- nps_score_-100to100 (int): NPS-style score from -100 to 100
- feedback_text (text): Optional free text

## data_quality_issues.csv
- date (date): Issue detection date
- source_system (text): Source where issue detected
- issue_type (text): Missing Values | Duplicate Records | Invalid Codes | Late Feed | Schema Change
- affected_table (text): learners | programs | enrollments | assessments | surveys
- count (int): Number of affected records
- severity (text): Low | Medium | High

## automation_workflows.csv
- workflow_id (text): Workflow ID
- workflow_name (text): Workflow name
- run_datetime (datetime): Execution timestamp (local)
- status (text): Success | Partial | Failed
- duration_seconds (int): Run duration
- records_processed (int): Rows processed that run
