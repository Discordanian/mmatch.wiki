Loading data for Arizona starting with questions.  Made this change to facilitate:

ALTER TABLE `question` 
modify  `org_multi_select` tinyint(1) DEFAULT 1

Question ids 28 through 38 are the AZ questions.  Used existing groups.  No choices added yet.

Adding choices.  Made this change:


alter TABLE `question_choice`
modify `sort_order` int(10) unsigned NOT NULL