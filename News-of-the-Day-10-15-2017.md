Created a new database MM_StL_UAT

Will be adding in all tables in use.  Leaving behind rows from Alan's earliest test set.

Added an index on question_group to prevent duplicates in the ordering column, page_num

(Distracted) Added trigger to question_group to add audit columns.  This was a test; probably want modified on more than created.

Added question but not columns question_text, org_multi_select.  Included Unique constraint on sort_order so that sort-order is unique within its group.

Added question_choice, 2 indexes to make sort and text unique within its question.

Changed direction, went back to adding rough test data into MoveM for the sake of faster progress.  Added customer question text to the questions, one organization "Test Org 1" zip code 63104 ... but then added more choices to some of the last questions.