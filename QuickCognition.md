## 1. Introduction

### 1.1 Purpose:
QuickCognition is a flashcard based study program that focuses on providing various study techniques to help students. The purpose of this wiki is to function as an information document of requirements in the development of QuickCognition. The requirements later described in the wiki help create priorities and act as milestones during the development of the software.

### 1.2 Scope:
QuickCognition is a web based app that will allow users to create flashcards and review made cards though various methods such as matching and free response. In addition, the user will be able to access real-time reports showing how a users study progress on a set of cards. 

### 1.3 Story Cards
* Login function: Users will enter email and password and it must match what was saved in database during registration process
  * Test Cases:
      * User enters matching email and password = login into system
      * User enters matching email and incorrect password = user unable to login
      * User enters incorrect email and correct password = user unable to login, error message "Invalid email or password"
      * User enters incorrect email and incorrect password = user unable to login, error message "Invalid email or password"


* Make/edit/delete flashcards: As a user I should be able to create flashcards by entering a set of text to be stored on each of 2 sides of the flashcard. I should also be able to make changes to existing flashcards I created and delete created flashcards. 
  * Test Cases:
      * Created flashcard will be saved in database
      * Changes to the flashcards should be reflected in the database
      * Deleted flash cards should be removed from database

* Share flashcards with code/link: As a user I should be able to create a unique code for an existing flashcard set. Another user can enter this code and be able to view and study the same flashcard set, but not be able to edit the flashcards.
  * Test Cases:
      * User1 creates flashcard_set1 and gives link to that set to user2 = user2 can view user1’s flashcard_set1
      * User1 creates flashcard_set1 and gives link to that set to user2 = user2 can not edit user1’s flashcard_set1
      * User1 creates flashcard_set1 and gives link to that set to user2 = user2 can not view user1’s flashcard_set2

* View flashcard sets: Users are able to view existing sets of flashcards in sequence (random or in order), with options to view the front, back, or both sides. 
  * Test Cases:
      * User clicks 'next' button = the displayed flashcard changes to the next one in the set (assumes current card is not the last one in the set)
      * User clicks 'next' button when displayed flashcard is the last in the set = the current card changes to be the first card in the set
      * User clicks 'previous' button = the displayed flashcard changes to the previous one in the set (assumes current card is not the first one in the set)
      * User clicks 'previous' button when displayed flashcard is the first in the set = the displayed flashcard changes to the last card in the set
      * User clicks 'flip' button = the currently displayed card will show the side opposite to the side currently being shown
      * User clicks home button = the user's current page is changed to the homepage

* Users can study with flashcards by selecting the “matching” study method and a pre-existing set of cards. The user will then be shown two columns of flashcards from the set, with no duplicates among each column individually, with the columns being on opposing sides of the card (i.e. one column has fronts of cards and the other has backs). The user will be tasked with matching the front of a card from one column with the back of the same card in the other column. Once all cards have been selected, the user will be informed which selections were incorrect.
  * Test Cases:
      * User makes a selection for all matches and clicks 'submit' button = match correctness is evaluated and popup with % score is displayed
      * User clicks 'submit' button without making a selection for all matches = error message is displayed "Not all questions have been answered"
      * User selects correct match = no incorrect match notification upon evaluation
      * User selects incorrect match = user is notified of incorrect match upon evaluation 

* Users can study with flashcards by selecting the “free response” study method and a pre-existing set of cards. The user will be shown one side of a flash card and  the user will have to input the “answer” to the card. If the given answer matches what is saved in the database then will be informed if it was correct, else the user will be informed of the correct answer.
  * Test Cases:
      * User shown card with card and user input matches = output correct (ex: user shows card 9*9, user input 81 = correct)
      * User shown card with card and user input does not match = output incorrect (ex: user shows card 1+1, user input 3 = incorrect)
      * User shown card with card and user input is blank = output incorrect (ex: user shows card 9*9, user input “ “  = output incorrect)

* Study session grading/tracking over time: This function should be able to track how well the individual is able to retain information from flash cards during a study session by showing a percentage grade
  * Test Cases:
      * User gets 0 cards correct out of 10 = 0%
      * User gets 5 cards correct out of 10 = 50%
      * User gets 10 cards correct out of 10 = 100%

* Groupings of flashcards/subgroupings of flash cards: Users should be able to group existing flashcards they have created. Flashcard groups will have a name, and consist of either flashcards or groups of flashcards but not groups of groups of flashcards.
  * Test Cases:
      * User adds existing flashcards to a new group called group1 = user is able to later view, study with, and add/remove cards from group1
      * User adds existing flashcard groups(all of which consist of flashcards only) to new group called metagroup1 = user is able to  later view, study with, and add/remove flashcard groups from metagroup1
      * User tries to add existing groups of groups of flashcards to a new group = error notification is displayed: “groups of groups of groups are not allowed”
      * User tries to add an existing flashcard group to a group of flashcards = error notification is displayed: “group members must be of the same type"







