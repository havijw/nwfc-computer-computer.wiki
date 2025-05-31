# Using Computer-Computer

This document outlines the intended steps to use Computer-Computer to create an initial placement of students in courses.

1. Create a course information spreadsheet with the columns below. The column titles do not need to match, but the columns must be in the right order.
   - Period
   - Title
   - Subject areas (comma-separated: “ELA, ESL” or “History, ELA”)
   - Teachers (comma-separated)
2. Create a form with the following questions (again, order matters but not exact titles):
   - Name
   - 1st period first choice
   - 1st period second choice
   - 2nd period first choice
   - 2nd period second choice
   - 3rd period first choice
   - 3rd period second choice
   
   The results should upload to a spreadsheet with the columns in the same order as the questions. Response options for each of the questions must be titles that exactly match the titles in the course information sheet.
3. Once all the student responses are in, insert a new column after the name column (so the new column is the second column) and add “ESL” in each row for a multilingual learner. This column will be used to ensure multilingual learners are placed in a course with “ESL” as a subject area in the course information spreadsheet. You can add additional subject area requirements for other students, and they are guaranteed to be placed in at least one course in that subject area.
4. Export the spreadsheets as TSV: select **File > Download > Tab Separated Values (.tsv)** in the course information and student response spreadsheets. Save the files somewhere you can find, and call them something like “courses.tsv” and “student-preferences.tsv”.
5. Open <https://havijw.github.io/nwfc-computer-computer/> and drag-and-drop the TSV files to the appropriate locations.
6. Once the solver has finished, select the “download” icon in the top right of the course assignment section. This will download a TSV file called “course-assignments.tsv”. You can also inspect the results on the website.
7. Upload the “course-assignments.tsv” file to Google Drive, for example by dragging and dropping the file into a folder. This will create a spreadsheet with the students placed in each course as columns, which you can divide up by period or organize any other way to continue to refine the results.
