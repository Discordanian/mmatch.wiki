## Customer View
###  User Interface Organization
Graphical elements need to be added (logo, help and motivational text)

### Group questions per "question_group". Related: 
- Order according to sort order.
- Provide help text for each group eg "Some organizations work with people in specific identity and professional categories on issues related to that identity. If you feel excited to do movement work with some of the ..."
- Randomize choices where question calls for it
- Randomize list of organizations

### When only (n) organizations are found in a given zip code, show the organizations as is currently done but hide the questions.

### When a question is added, default the response for organizations that had already completed their setup. The default is controlled by a flag on the question table.  (Bob wants to finish this)

### Two Way Communication;
- Allow customer to select organization(s) and request contact.

Q: how would the user experience for this looks/works?

_Bob A_: It should be a modified version of the questions as, "Can you support one or more of these organizations?" I believe this has a number of advantages.

Q: how to do this without compromising privacy of users?

_Bob A_: Provide only contact information the customer provides to the organizations the customer selects.  Do not give the organizations the answers to the questions. Do not store the customer contact information on database. Do cc the customer on any correspondence with the org.

- Ask customer to let us see their selections for our research. Do not associate these answers to any customer identifiable information.  We could one-way hash the IP address to aid in separating unique visits.

- Display email for Movement Match.  This is important to get feedback from the users.

- Possibly a whole link to a page for movementmatch. Go big! (Alan.. can you expand on this)

- Need to provide credit to open source and free sources that are used to provide service


## Organization Maintenance
### Do not allow the public to add an organization

### Add a unique key to organization name.
Related:
- Review database for similar data quality opportunities.