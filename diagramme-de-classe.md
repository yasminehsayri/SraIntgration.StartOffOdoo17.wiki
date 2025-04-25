classDiagram
    class OnboardingOffboarding {
        +Char name
        +Many2one employee_id
        +Selection type
        +Date start_date
        +Selection state
    }

    class HrEmployee {
        +Date birthday
        +Integer age (computed)
    }

    class HrJob {
        +Text experience
        +Text key_words
        +Text skills
        +_get_keywords()
    }

    class HrApplicant {
        +Binary cv_file
        +Char cv_filename
        +Float ats_score
        +_validate_cv_file()
        +_process_cv_and_score()
    }

    class CandidateCV {
        +Many2one name (hr.applicant)
        +Many2one job_id (hr.job)
        +Binary cv_file
        +Char cv_filename
        +Date application_date
        +Char departement
        +Text extracted_text
        +Float ats_score
        +_calculate_ats_score()
    }

    class EmployeeMaterial {
        +Many2one employee_id
        +Char material_name
        +Text description
        +Date date_assigned
        +Char serial_number
    }

    class EmployeeAccess {
        +Many2one employee_id
        +Char access_for
        +Text description
        +Date start_date
        +Date end_date
    }

    %% Relations
    HrEmployee <|-- OnboardingOffboarding : employee_id
    HrEmployee <|-- EmployeeMaterial : employee_id
    HrEmployee <|-- EmployeeAccess : employee_id
    HrApplicant --> HrJob : job_id
    CandidateCV --> HrApplicant : name
    CandidateCV --> HrJob : job_id
