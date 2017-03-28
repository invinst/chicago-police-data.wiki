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

# April

## Final findings ('FINDING_CODE' vs 'final_finding', 45 mismatches of 3185)

* A disproportionate number of mismatched final findings in April have their `category` column listed as `operation/personnel`: 9/45 in mismatches vs. 46/3140 in non-mismatches.
* Disproportionately many have their `final_finding` column as `sustained`: 39/45 vs. 2/3140. For `FINDING_CODE` it's 27/45 vs 89/3140. For `result` it's also 39/45 vs. 2/3140 (this is probably equivalent information to the `final_finding` column within the pre-2016 CPDB dataset.)
* A disproportionate number of the mismatches had `Excessive Force - Use Of Firearm / Off Duty - No Injury` as their `allegation_name`: 16/45 vs 132/3140.

## Categories ('CURRENT_CATEGORY' vs 'category', 1872 mismatches of 3185)

* `EXCESSIVE FORCE / ON DUTY - INJURY` for both `CURRENT_CATEGORY` and `INITIAL_CATEGORY` is disproportionately present in the mismatches.
* On the other hand, `RACIAL / ETHNIC, ETC.` is disproportionately present in the matches for the same columns.
* `Arrest/Lock-up Procedures` is disproportionately present as well for `category` in the mismatches.
* `Excessive Force - Use Of Firearm / Off Duty - No Injury` and `Unnecessary Display Of Weapon / Off Duty` are both very present in mismatches, but not present at all in matches.
* Almost all the mismatches are `Unsustained` in `result` and `outcome_edit`, whereas it is a significant part but not a majority of the matches (though note that it is the most common in general)