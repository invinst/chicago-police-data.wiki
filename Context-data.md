# Officer lists

The Invisible Institute maintains a database of every officer ever employed by the CPD for the purposes of the CPDB project, separate from this repository, but the primary data sources for it exist in `/context_data/`:

- `CPD Employees active-duty-only.csv`
- `CPD Employees, one row per individual, final rank.csv`
- `CPD Employees, one row per unit assignment per officer.csv`
- `Merge_Sworn_Salary.csv`

(each also has an Excel version)

However, these ostensibly complete lists do not actually seem to contain all officers, as FOIA'd complaint/shootings data will often list officers which cannot be found in these lists. Some of these are because of incorrectly entered information, but others appear to be genuine officers - some of which, of course, are not in the original lists simply because they are new, and entered CPD records only after the original list was compiled. In the database used for CPDB, such officers are added from each new dataset when they seem to be genuine records not already contained in the database.

Currently, the November and October datasets have not yet been added to the CPDB database, but all others have.

The primary identifying columns common to these datasets are `'LAST_NME', 'FIRST_NME', 'RACE', 'APPOINTED DATE'`; these four together seem to be fairly good at specifying an officer uniquely. All datasets except for the active employees one also have columns labeled `'STAR1', 'STAR2', etc.` which gives the complete history of an officer's star number (badge number), which are switched when they change units. It should be noted that the unit history dataset does **not** add on a new star number for each subsequent unit change record, but instead simply anachronistically has the full star number history on each row associate to an officer.

# Supplementary CPD information

The following files in `/context_data/` contain information documenting aspects of the CPD officer data:

- `Categories.xlsx`
- `Rank codes, names and definitions.xlsx`
- `sustained_penalty_codes.csv`
- `Location Codes.png`
- `Commendations & Promotions.csv` (Excel file also exists)

## Unit information

The Invisible Institute is trying to build unit histories for each officer in its database. The units are documented in `Unit names.pdf` and `Current_and_Past_CPD_Units_2016-05-06.csv`. The file `CPD Employees, one row per unit assignment per officer.csv` should be enough to reconstruct these histories, but there are many unusual or seemingly contradictory records in it (e.g. seemingly nonsensical patterns of unit assignments in close proximity to one another), which combined with the known incompleteness of all the records, means that the information must be seen as only an approximation of reality. Assessing how accurate/complete these records are and finding ways to improve the unit histories is an important goal at the moment.

# IPRA information

- `IPRA Investigators' Info.xls`