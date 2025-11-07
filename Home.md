Welcome to the FINALS-BSIT31A3-RED-DANIEL_RAFAEL wiki!
What is "BookSwapHub"?
Think of it as a website you're building where people can trade their old books with each other.

A user signs up for an account.

They can list all the books they own and are willing to trade.

They can browse books listed by other people.

If they see a book they want, they can offer one of their own books in exchange.

The other person can then accept or reject the trade offer.

How You've Organized the Code
You've built this like a professional a-la-carte restaurant, which is a great way to code. Instead of one giant, messy kitchen, you have separate stations:

The Website (Presentation Layer): This is the "dining room" and the "waiter." It's what the user sees and interacts with—all the webpages, buttons, and forms. When a user clicks "Add a book," the waiter (this layer) takes that information.

The Brains (Application Layer): This is the "head chef." The waiter brings the order here. This part doesn't know how the food is made, it just knows the rules: "We need a book, it must have a title and author," or "To make a swap, we need a book from user A and a book from user B."

The Back Room (Infrastructure Layer): This is the "kitchen" and the "pantry." This is where the database (the pantry) lives and where the actual work gets done. It handles all the nitty-gritty details, like physically storing the book's info in the database or pulling up the details for a swap request.

What Your "Pantry" (Database) Stores
Your app needs to remember three main things:

Users: Who is who? (Name, email, password)

Books: What books are on the site? (Title, author, condition, and who owns it)

Swap Requests: Who is trying to trade what? (Who sent the offer, who received it, what book they're offering, what book they want, and whether the offer is pending, accepted, or rejected)

What a User Can Do on the Site
Here are the main features you've built, explained by the webpage links:

Books/Create: A page where a user can add a new book to their collection, including uploading a picture of it.

Books/Mine: A page showing the user all the books they have personally put up for trade. They can also edit or delete their books from here.

Books/Index: The main browsing page where a user can see all the books listed by everyone on the site.

Users/Profile/{id}: A public page where you can see a specific user and all the books they have available for swapping.

Swaps/Create: The page where a user actually makes a trade offer. (e.g., "I'll trade my 'Harry Potter' for your 'Lord of the Rings'").

Swaps/Incoming: A personal inbox showing all the trade offers other people have sent to you. You can "Accept" or "Reject" them here.

Swaps/Outgoing: A page that shows all the offers you've sent to other people and whether they are still pending. You can also "Cancel" an offer you've made.