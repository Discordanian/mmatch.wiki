* Improve guidance text on search page (i.e. You may select up to 3 choices on each question)
* set default search distance to 100 miles <done>
* Add more fields to JSON download, such as customer notice, mission statement, contact information <done>
* Show more fields on search & filter results, customer notice, mission statement, contact information
* Add logo
* Add background image <done>
* migrate password self reset code <done>
* observe org active indicators on search results <done>

In order to facilitate having the default zip code and distance, I (Alan) created a branch called az-only in git. This is probably not the best way to do this longer term, because any time you make changes to the master branch you have to remember to merge them into the az-only branch.