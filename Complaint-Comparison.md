This page will document comparisons between the various datasets of complaints (April, June, October/December merge, November, CPDB). Note that the Oct/Dec sets are merged (and both under 'oct_name') because they are the same rows; the December request was simply for more columns for the same records.

Here is a dictionary of column names, of the form `'cpdb_name': {'april_name', 'june_name', 'oct_name', 'nov_name'}`.
<pre>
col_trans = {
    'crid': ['Complaint_Number', 'Complaint_Number', 'CR_NO', 'Complaint_Number'],
    'cat_id': ['CURRENT_CATEGORY_CODE', None, None, None],
    'category': ['CURRENT_CATEGORY', 'Accused_Complaint_Category', 'FINAL_COMPLAINT_CATEGORY', 'Accused_Complaint_Category'],
    'officer_first': ['Accused_Officer_FName', None, 'OFFICER FIRST NAME', None],
    'officer_last': ['Accused_Officer_LName', None, 'OFFICER LAST NAME', None],
    'officer_name': [None, 'Accused_Name', 'NAME', 'Accused_Name'],
    'gender': [None, 'Accused_Gender', None, 'Accused_Gender'],
    'race': [None, 'Accused_Race_Code', 'RACE', 'Accused_Race_Code'],
    'star': ['Accused_Star', 'Accused_Star', 'OFFICER STAR NUMBER', 'Accused_Star'],
    'rank': ['Accused_Position', 'Accused_Current_Rank', None, 'Accused_Current_Rank'],
    'unit': ['Accused_Unit', 'Accused_Current_Unit', 'UNIT', 'Accused_Current_Unit'],
    'birth_year': [None, 'Accused_Birth_Yr', 'YEAR OF BIRTH', 'Accused_Birth_Yr'],
    'appt_date': ['Accused_Appointment_Date', 'Accused_Date_of_Appt', 'DATE_OF_APPOINTMENT', 'Accused_Date_Appointed'],
    'allegation_name': [None, None, None, None],
    'incident_date': ['Incident_Time_Start', 'Incident_Datetime', 'INCIDENT_DATE', 'Incident_Datetime'],
    'beat': ['Beat', 'Beat', None, 'Beat'],
    'location': ['Address', 'Location_Code', None, 'Location_Code'],
    'recc_finding': [None, 'Accused_Finding', None, 'Accused_Finding'],
    'recc_outcome': [None, 'Accused_Recommended_Discipline', None, 'Accused_Recommended_Discipline'],
    'final_finding': ['FINDING_CODE', 'Accused_Final_Finding', 'FINAL_FINDING', 'Accused_Final_Finding'],
    'final_outcome': ['Discipline_Code', 'Accused_Discipline', 'ACTION_TAKEN', 'Accused_Discipline'],
    'investigator_name': [None, 'Investigator_Name', None, 'Investigator_Name']
    }
</pre>

Comparisons across datasets (mostly just 2016 datasets vs. pre-2016 CPDB) were performed on the columns corresponding to the 'category', 'recc_finding', 'recc_outcome', 'final_finding', 'final_outcome', and 'investigator_name'. All mismatches where one of the datasets simply had a blank entry (and the other didn't) were thrown out, since blank fields are extremely common across all columns in all of the data, so it is hard to draw any information out of them.

Keeping in mind that relatively small numbers of discrepancies can probably be explained away and so should be ignored, the biggest differences were as follows:

* Between the April dataset and the pre-2016 CPDB data, there were a total of **3185** common records, of which

* * **45** had differing final findings

* * **1872** had differing category codes

* * **1947** had differing investigators

* Between the June dataset and the pre-2016 CPDB data, there were a total of **13832** common records, of which

* * **41** had differing investigators

* Between the November dataset and the pre-2016 CPDB data, there were a total of **47645** common records, of which

* * **89** had differing final findings

* * **27599** had differing final outcomes

* * **2231** had differing category codes

* * **37** had differing investigators