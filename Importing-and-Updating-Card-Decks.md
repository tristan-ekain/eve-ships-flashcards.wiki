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

### Backup First!

Before attempting to update your card deck, do a backup. It's easy, so do it now!

* Open your profile in Anki
* Select _File -> Export..._
* Select "Anki Deck Package" in _Export Format_.
* Select "All Decks" in _Include_.
* Check all checkboxes.
* Click _Export..._, and save the file.

You now have a backup that you can import into a clean profile in case things go wrong. As the backup contains the scheduling information, your learning progress will not be lost.

### Normal (Simple) Updates

When a new version of a card deck is released (with corrections to existing cards, or with new cards), it is possible to import this into an already existing local card deck. This will keep your learning progress information intact.

In most cases (cards were added or existing cards were modified) the steps for an update are exactly the same as the steps for the initial import; so you can just follow the instructions for that. After the update, Anki displays the import results, which should read something like this:

    Updated 0 of 297 existing notes.
    3 cards imported.

The numbers will be different, but as long as they are not all 0, the import has succeeded.

In case the internal structure of the cards was changed (like fields were added or removed, or their order changed), the update requires more work. Check the section about that for details.

## Updating with Structural Changes

If the updated card deck contains structural changes (fields added or removed, or their order changed), updating is not as easy as just importing the new card deck package. When attempting that, Anki will display a message like this:

    Updated 0 of 296 existing notes.
    Some updates were ignored because note type has changed:
    ...

In these cases, some manual changes have to be made before the update can happen. If this is necessary, the release notes for the respective card deck version will mention what to do.

## Updating: the Special Cases

This section describes certain cases that make updating to a new card deck version a bit more complicated. Refer to them if the release notes instruct you to do so.

### Updating When Fields Have Been Added

If the new card deck version contains fields that the version you have imported did not have, you first have to add these fields to your local profile. Anki cannot do that itself unfortunately. Don't forget to make a backup first!

The release notes for the card deck you want to import should provide you the full fields list. Using the following steps, you have to change the fields list in your profile to match that.

* Open your profile in Anki.
* Select _Tools -> Manage Note Types..._.
* Select the note type you want to change ("Ships").
* Click _Fields..._.
* To add a new field, click _Add_, enter the field name (must match exactly, including upper/lower case), and click _OK_.
* After you made all changes, close the dialog.

If you made a mistake when adding a new field, you can either delete and re-add it, or rename it. You can also change the order of the fields. However, never remove existing fields. This will remove the field from all cards, so this information is lost. In such a case, you have to restore from a backup.

After you have made all changes, the fields list must look exactly as the one you were given in the release notes. This includes the order of the fields.

Before you can import the update, you first have to do something else: Fixing the update's timestamps. See the section about that for details.


### Fixing the Timestamps in the Update Card Deck

If you had to make changes to your local Anki profile before an update (like adding new fields), you cannot directly import the update afterwards. If try, Anki might import new cards, but it will not import any modifications to existing cards.

The reason for this is timestamps. Every card in your profile has a timestamp. When you changed your cards, e.g. by adding a field, that updated the cards' timestamps. Similarly, the card in the updated card deck package also have timestamps. When you import the update, the cards with the newer timestamp "wins".

To fix this, you have to change the timestamps in the update card deck. This requires a few steps, but works reliably:

* Open Anki, and create a new profile. This profile is only needed temporarily; you can use it afterwards.
* Import the update card deck package into this profile.
* Add and immediately remove a field. See section [Updating When Fields Have Been Added][#updating-when-fields-have-been-added] how to do that. This is the quickest way to modify all cards at once.
* Export your cards into a card deck package:
    * Select _File -> Export..._.
    * Set _Export Format_ to "Anki Deck Package".
    * Set _Include_ to "All Decks".
    * Uncheck _Include Scheduling Information_.
    * Check _Include media_.
    * Click _Export..._ and save the file.

The card deck package you have just created has timestamps that are newer than the ones of the cards you use for learning. You can now update your profile using this package.

