Bob Notes as of 11/3 @ 5:30

a) zip = 85001 @ 1 mi.  Select Arts in 1st question.  All eliminated; questionnaire disappears, remaining bar is solid yellow.  Hitting Back button is a workaround but no way to know that. **Does this happen to anyone else?  I can't repro --Kurt**

Y) Randomize order of organizations shown.**I can do this but do we need this in v1? --Kurt**

z) Somewhere, it would be good to echo the zip code and distance entered on the prior page.  At top and bottom?


* Improve guidance text on search page (i.e. You may select up to 3 choices on each question)
! "Choices are not comprehensive.  You may not find what you are looking for.  If you do not see what you want, it is because none of the organizations in your area created that choice you are looking for. Skip any question that does not help you to match to an activist organization." **Done**
* set default search distance to 100 miles **Done**
* Add more fields to JSON download, such as customer notice, mission statement, contact information **Done**
* Show more fields on search & filter results, customer notice, mission statement, contact information  **Kurt TODO**
* Add logo
* Add background image **Done**
* migrate password self reset code **Done**
* observe org active indicators on search results **Done**

In order to facilitate having the default zip code and distance, I (Alan) created a branch called az-only in git. This is probably not the best way to do this longer term, because any time you make changes to the master branch you have to remember to merge them into the az-only branch.