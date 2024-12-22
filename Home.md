Welcome to the bookshelf wiki!


Current fetch situation:

*     User bookshelf makes 1 fetch for basicBookshelfInfo, occurs every time the user enter the bookshelf page.
*     Entering a book page makes 1 fetch for that specific book, is not stored locally and will continue to require 1 fetch.
*     Sorting by titles requires no fetch, because basicBookshelfInfo is already locally saved.
*     Sorting by author/rating (& soon date) fetches ALL books of that user, i.e all documents and will depend on how many books the user has in their library.
*     But when all books have been fetched and the user enters a book page, no fetch is needed, the book has been stored locally by the ALL fetch.
*     But when exiting the bookshelf and reentering it, all has been wiped, i.e sorting again requires fetch of ALL books