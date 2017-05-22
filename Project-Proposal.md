Problem statement：
  I want to build a web app to track the latest update on anime and manga; also for people to post their own 
  manga. 
A high level description of your proposed solution: 
  By login to the website, you can customize your follow list. Provide search and view for unregistered users.

Potential domain objects: 
  anime, manga, comic books.

Potential human users for your domain: 
  publisher, reader, writer
 
List of goals the user could accomplish using your Website
  The reader can search, follow, read, and leave common message.
  The publisher can see hits, rate, and upload new book
  The writer can upload their own work, communicate with readers,

List of relations with other users
  Reader can follows a publisher or writers; sends a message to another user.
  Publisher can post their manga or anime; charge the readers for reading.
  Writer can post their own work; reply to readers common.

List of relations with domain objects
  Readers likes a publisher, reader likes a writer
  Publisher owns writers, publisher likes a write
  Writer creates manga, writer receive money from publisher

List of relations with other domain objects
  Writers owns many manga which could belongs to many publishers,
  Publisher owns many anime,
  Publisher owns many writers,
  
