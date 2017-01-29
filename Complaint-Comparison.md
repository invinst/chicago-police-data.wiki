This page will document comparisons between the various datasets of complaints (April, June, October, November, CPD).

Here is a dictionary of column names, of the form `'cpdb_name': {'april_name', 'june_name', 'oct_name', 'nov_name'}`.
<pre>
{
    'crid': ['Complaint_Number', 'Complaint_Number', 'CR_NO', 'Complaint_Number'],
    'cat_id': ['CURRENT_CATEGORY_CODE', None, None, None],
    'category': ['CURRENT_CATEGORY', 'Accused_Complaint_Category', 'FINAL_COMPLAINT_CATEGORY', 'Accused_Complaint_Category'],
    'officer_first': ['Accused_Officer_FName', None, None, None],
    'officer_last': ['Accused_Officer_LName', None, None, None],
    'officer_name': [None, 'Accused_Name', 'NAME', 'Accused_Name'],
    'gender': [None, 'Accused_Gender', None, 'Accused_Gender'],
    'race': [None, 'Accused_Race_Code', None, 'Accused_Race_Code'],
    'star': ['Accused_Star', 'Accused_Star', None, 'Accused_Star'],
    'rank': ['Accused_Position', 'Accused_Current_Rank', None, 'Accused_Current_Rank'],
    'unit': ['Accused_Unit', 'Accused_Current_Unit', 'UNIT', 'Accused_Current_Unit'],
    'birth_year': [None, 'Accused_Birth_Yr', None, 'Accused_Birth_Yr'],
    'appt_date': ['Accused_Appointment_Date', 'Accused_Date_of_Appt', 'DATE_OF_APPOINTMENT', 'Accused_Date_Appointed'],
    'allegation_name': [None, None, None, None],
    'incident_date': ['Incident_Time_Start', 'Incident_Datetime', 'INCIDENT_DATE', 'Incident_Datetime'],
    'beat': ['Beat', 'Beat', None, 'Beat'],
    'location': ['Address', 'Location_Code', None, 'Location_Code'],
    'recc_finding': [None, 'Accused_Finding', None, 'Accused_Finding'],
    'recc_outcome': [None, 'Accused_Recommended_Discipline', None, 'Accused_Recommended_Discipline'],
    'final_finding': ['FINDING_CODE', 'Accused_Final_Finding', 'FINAL_FINDING', 'Accused_Final_Finding'],
    'final_outcome': ['Discipline_Code', 'Accused_Discipline', 'ACTION_TAKEN', 'Accused_Discipline']
    }
</pre>