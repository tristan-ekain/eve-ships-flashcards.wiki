## What is a Note Type

A Note Type defines the fields (and their order) for a certain type of cards. For example, vocabulary card could have the following fields:

* German: the German word you want to learn.
* English: what that word means in English.
* Notes: Additional notes about the word, e.g. how it's used in context.

The note type for the EVE Ship Flash Cards contain more fields, but the principle is the same.

## Why Modify the Note Type

If a new version of a card deck package contains other (usually additional) fields than the cards in your local Anki profile, the local note type has to be changed to match the one in the updated card deck package. Otherwise an import is not possible.

Before you make any modifications, please create a backup first. You might lose data irrevocably otherwise. See [Backup Your Profile](Backup-Your-Profile) for instructions.

## How to Modify the Note Type

To modify a note type, select _Tools -> Manage Note Types..._. Then select the note type you want to change (in this case it's called "Ship") and click _Fields..._. This opens a dialog in which you can make changes.

The following sections explain the various changes you can make.

### Adding a Field

Click _Add_, enter the field's name, and confirm with _OK_. Please make sure to enter the field name correctly, including correct upper-/lowercase.

### Renaming a Field

Click _Rename_, enter the field's new name, and confirm with _OK_. Please make sure not to rename existing fields unless explicitely instructed to do so by the update card deck's release notes.

### Changing Field Order

Select the field you want to move to another position, click _Reposition_, enter the new position and confirm with _OK_. The order of the fields matters, so please make sure that in the end the order is identical to that of the card deck package you want to import.

### Deleting a Field

Deleting a field immediately removes it from all cards. **This is not undoable, so please create a backup first**.


## After Modifying the Note Type

Modifying a note type updates the timestamp of all affected cards. This can cause issues for later imports, and should only be done when the release notes of an updated card deck say so. Please see [Updating Timestamps in a Card Deck](Updating-Timestamps-in-a-Card-Deck) for details.