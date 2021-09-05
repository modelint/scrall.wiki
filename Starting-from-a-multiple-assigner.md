A single assigner manages competition on an association for all instances on each side of that association. In the Customer-Clerk example, any Customer instance might be associated with any Clerk instance on R1.

A multiple assigner manages competition among a subset of instances on each side of the association. Let’s say that we add a Department class and relate it to both Customers via R2 and Clerks via R3 to reflect the fact that Customers and Clerks are in a particular Department. Now we want a separate assigner state machine instance per Department to manage only those Clerks and Customers in that Department.

So a multiple assigner designates some partitioning class, in this case, Department, and then supplies a separate state machine instance per partitioning class instance. Thus, we can use instances of Department as starting points for relationship navigation. So, you could do this:

	availableClerks ..= /R3/Clerk( !Serving customer ) // LEGAL

Navigation implicitly begins from the associated Department instance across R3 to select all of that Department’s Clerks who are not busy.