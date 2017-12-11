# Project Description

Moood is a tool meant to help designers mood board in a completely novel way. Mood boarding is a popular design exercise where images and text are gathered that encompass the mood or feel of a group or product. Right now, designers just make lists of images that exhibit the mood they want their project to have. They use sites like Pinterest, or possibly just save the images to their computer. These methods work, but lack a stylistic element because even though all the images are in one place, they are still separate from each other. Mood boards created like this fail to convey a sense of flow or unity. Moood will allow designers to style mood boards by placing images wherever they want, and composing them in way that communicates their goal better than if these images were just in a list. Designers can even create collaborative boards so that the entire team can contribute. Moood operates in real time, with each person viewing the same board being able to see how images and text are being edited by the other contributors. Mood boards can then be published with production level styling so they can be shared with other design teams, clients, or even investors. This makes sharing mood boards incredibly easy, as you just need to share a link to the published board which is one image, instead of a link to a Pinterest board that a client would have to navigate one image at a time. Moood even integrates with Pinterest, giving designers who are moving over from that platform easy access to their images. Design firms can create a corporate account and group all their designers under it, presenting one place where a client can see the entire works of the firm. Moood will revolutionize the way that designers view mood boarding, and will facilitate it as an incredibly desirable skill.

Problem Statement: Mood boarding is done haphazardly and unprofessionally now as no tool gives designers the ability to adequately compile and alter a collection of images collaboratively.

Solution: Moood will provide an environment where designers get a full range of control of their mood board. They can move and resize images, create their own text, and invite their team members of mentors to help out. Moood even makes switching from Pinterest easy because it integrates with Pinterest API, and can import your images. 

Domain Objects:
1. (Moood) Board - This is the object that will store the state of a user’s mood board. Users can add images and text to it, and can edit it using the board edit screen. They can also share boards so that other users can contribute to them.
* A Board can have multiple Reviews
* A Board can have multiple Profiles that have permission to edit it, but only one owner


2. Profile - This domain object represents a profile for any user from this site. It tracks their Boards, friends, Images, and Reviews.
* A Profile contains multiple boards
* A Profile can have multiple Reviews


3. Review - This domain object is a comment left by one user to another. Can be placed on Boards or Profiles
* A Review can be placed on a Profile
* A Review belongs to the Profile that created it


4. Image - This object stores information about an image, such as its link and size. Users can place Images on their Boards and manipulate them, but they can also save them to their profile for use in multiple boards. 
* An Image can be placed on a Board
* An Image can be saved to a Profile


Human Users:
Viewer - This role is meant to only look at public Boards made by other users. They can save Boards to view later and post comments.

Goals:
* View Boards created by other users
* Save Boards for later viewing and inspiration
* Post Reviews on Boards to provide feedback and advice

User Relations:
* Viewers can subscribe to Businesses to get updates on when they create content
* Viewers can subscribe to Designers to get updates on when they create content

Domain Object Relations:
* A Viewer can save Boards for later viewing
* A Viewer can create Reviews on a Board or Designer’s profile

Designer - This role can create and edit Boards. They can also be added as a collaborator to Boards created by others and contribute to them.

Goals:
* Create a Board
* Edit a Board by creating and moving Images and Text
* Add other Designers to their Board

User Relations:
* Designers can add other Designers to their Boards so they can contribute
* Designers can be Friends with other Designers, meaning they will see all of each other’s updates and can add each other easily to their projects

Domain Object Relations:
* Designers can create Boards
* Designers can create Images on Boards
* Designers have one Profile

Business - This role represents a design company or form that wants to exhibit their work. They can add Designers to their profile and their work will can be viewed as a part of the Business. 

Goals:
* Add Designers to their profile
* Display the work of all of their designers collectively
* Link their profile to those of other Businesses to show who has hired them and what became of their work

User Relations:
* Businesses can add Designers to their profile
* Businesses can link to other Businesses, to show who had hired them and who they might’ve hired

Domain Object Relations:
* Businesses can aggregate Boards on their profile
* Businesses can leave comments on Boards and Businesses and Designers