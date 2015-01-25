## Card Decks

A card deck is a collection of flash cards. These cards can be stored in a local Anki profile (where you can learn them), and they can also be saved in a file (card deck packages; file names end in ".apkg").

You can import cards from a card deck package into a local Anki profile, and you can also export cards from your profile into a card deck package.

## Importing a Card Deck into Anki

If you have downloaded a card deck package that you want to import a local Anki profile, then follow these steps:

* Open Anki.
* Open an existing profile into which you want to import the cards, or create a new one. It is recommended to have a different profile for each distinct topic you want to learn.
* Select _File -> Import..._, then select the card deck package you want to import.  
Alternatively you can just double-click the card deck package file in your file browser.

## Updating a Card Deck

### Backup First!

Before attempting to upgrade your card deck, do a backup. It's easy, so do it now!

* Open your profile in Anki
* Select _File -> Export..._
* Select "Anki Deck Package" in _Export Format_.
* Select "All Decks" in _Include_.
* Check all checkboxes.
* Click _Export..._, and save the file.

You now have a backup that you can import into a clean profile in case things go wrong.

### Normal (Simple) Updates

When a new version of a card deck is released (with corrections to existing cards, or with new cards), it is possible to import this into an already existing local card deck. This will keep all learning related data in Anki intact, so Anki still knows which cards you have already learned and when it is time to relearn each card.

In most cases, when only new cards have been added or the contents of existing cards were changes, the steps for an update are exactly the same as the steps for the initial import; so you can just follow the instructions for that. After the update, Anki displays the import results, which should read something like this:

    Updated 0 of 297 existing notes.
    3 cards imported.

The numbers will most probably be different; as long as not both numbers are 0, the import has succeeded.

In case the internal structure of the cards was changed (like fields were added or removed, or their order changed), the update requires more work. Check the section about that for details.

## Updating with Structural Changes

If the updated card deck contains structural changes (fields added or removed, or their order changed), updating is not as easy as just importing the new card deck package. When attempting that, Anki will display a message like this:

    Updated 0 of 296 existing notes.
    Some updates were ignored because note type has changed:
    ...
    ...
    ...

In these cases, some manual changes have to be made before the update can happen. If this is necessary, the release notes for the respective card deck version will mention what to do.

### Updating When Fields Have Been Added

TODO