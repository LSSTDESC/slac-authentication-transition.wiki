
In some cases, we are finding that SLAC-recognized federated institutions are not sending all of the standard "attributes" (aka metadata) that should be provided when you log in with your credentials.  That is causing the SLAC IT invitation process to fail.

When an institution is a "federated institution" it means they agreed to a worldwide standard for identity providers.  This is governed by an organization called REFEDs and specifically we are talking about the category of federated institutions that fall under "[Research and Scholarship](https://refeds.org/category/research-and-scholarship)"  

The [R&S](https://refeds.org/category/research-and-scholarship) attributes are:
1) eduPersonPrincipalName (the federated username which is a security principal of the form username@domain)
2) email address
3) first name (given name) and last name (surname) OR a displayName containing the full name
The attributes received by SLAC are:
1) eduPersonPrincipalName="heather@slac.stanford.edu;heather@slac.stanford.edu"  (ePPN has multiple values, must be single value)
2) mail="heather@slac.stanford.edu"
3) givenName="Heather Maria"
4) familyName="Kelly"
5) displayName="(null)"
6) Identity Provider entityID="urn:mace:incommon:stanford.edu"

## My Federated Institution Is not 

SLAC IT has suggested we need DESC members who are using their credentials at a SLAC-recognized federated institution that is not providing the full set of attributes as described above, should reach out to their local IT department and request to be put in contact with the people who maintain their "Identity Provider".  It is also highly recommended that where there are multiple DESC members at the same federated institution with these problems, they should work together to reach out to their local IT departments.

## List of Institutions suspected of not provided the full set of required attributes



## List of Institutions that are not providing the full set of required attributes

Newcastle

University of Oxford

University of Portsmouth
