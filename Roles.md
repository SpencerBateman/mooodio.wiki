# Roles

Our app has 4 distinct roles users can take that all have different applications. They are:

1. Anonymous
This user is not logged in, and it just visiting the site. They can view the homepage, user search, user profile, and board view screens, but nothing else. However, boards can be marked as private, in which case an anonymous user cannot view it. Obviously since an anonymous user doesn't have an account, they cannot view their own profile, but they can view the profile of other users they find.

2. Designer
This is the basic account on Mooodio. They have access to all screens that aren't specific to the admin, and can create boards. When a board is marked private, Designers can be added to its list of collaborators. If the active Designer is in this list when visiting a private board, they will be able to view it as normal. Designers can also follow and be followed by other Designers and Companies. Unlike Anonymous, they have access to their profile page which allows them to track the state of their profile, and create boards.

3. Company
While Designers are the role for the individual, we wanted companies and organizations to have a presence as well. Companies are similar to designers in that they have access to all non-admin pages, but they see different things on each page. They do not have the ability to create boards, as they are intended to serve as an aggregate for Designers. Their profile lists the designers that belong to their Company instead. When viewing the page of a Designer, the Company can opt to hire this designer. If they do so, the Company will appear in that Designer's list of Companies, and the Designer will appear in the Company's list of Designers.

4. Admin
The administrator role is intended to be a front end role capable of editing almost everything about users and domain objects. When the admin logs in, they have a button on their profile that says "Enter Admin View". Following it will bring them to a screen where they can search for any Designer, Company, or Board by name. They can delete the results directly from the list or click on "Edit" to see a view containing more details about the object that admin is observing. From the "Edit" page, they can change any information about a user, such as their names, boards, who they are following, who's following them, and which companies they belong to. If the admin is looking at a Company, they can edit their list of Designers as well. 