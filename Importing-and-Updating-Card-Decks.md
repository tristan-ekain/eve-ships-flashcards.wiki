## Card Decks

A card deck is a collection of flash cards. These cards can be stored in a local Anki profile (where you can learn them), and they can also be saved in a file (card deck packages; file names end in ".apkg") for backup and exchange purposes.

You can import cards from a card deck package into a local Anki profile, and you can also export cards from your profile into a card deck package.

## Importing a Card Deck into Anki

If you have downloaded a card deck package that you want to import into a local Anki profile, then follow these steps:

* Open Anki.
* Open an existing profile into which you want to import the cards, or create a new one. It is recommended to have a different profile for each distinct topic you want to learn.
* Select _File -> Import..._, then select the card deck package you want to import.  
Alternatively you can just double-click the card deck package file in your file browser.

## Updating a Card Deck

When a new version of a card deck is released (with corrections to existing cards, or with new cards), it is possible to import this into a profile that already contains cards. This will add new cards, update existing ones, and most importantly keep your learning progress information intact.

The exact steps for an update depend on the kind of update. Most often it is very simple, but under some circumstances requires a bit more work. The following sections explain the different kinds. The release notes of a card deck package should mention which section applies.

**Important:** When updating, there is always the risk that something goes wrong and you lose data. So please  [create a backup first](Backup-Your-Profile).


### Normal (Simple) Updates

In most cases (cards were added or existing cards were modified) the steps for an update are exactly the same as the steps for the initial import; so you can just follow the instructions for that. After the update, Anki displays the import results, which should read something like this:

    Updated 0 of 297 existing notes.
    3 cards imported.

The numbers will be different, but as long as they are not all 0, the import has succeeded.

In case the internal structure of the cards was changed (like fields were added or removed, or their order changed), the update requires more work. Check the section about that for details.


## Updates with Note Type Changes

If the updated card deck contains structural changes to the cards (fields added or removed, or their order changed), updating is not as easy as just importing the new card deck package. When attempting to do that, Anki will display a message like this:

    Updated 0 of 296 existing notes.
    Some updates were ignored because note type has changed:
    ...

In these cases, some manual changes have to be made before the update can happen. If this is necessary, the release notes for the respective card deck version will mention what to do. Usually this involves [adding new fields](Modifying-the-Note-Type), [updating the time stamps of the card deck you want to import](Updating-Timestamps-in-a-Card-Deck), then importing the modified card deck. But again, the release notes will provide exact instructions.