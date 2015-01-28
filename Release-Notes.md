## 1.0.2-Proteus

### Fixed Errors

For 43 ships the "meta group" field was incorrect.

### Upgrade Instructions

Updating to this version is possible from version 1.0.1-Proteus.

The update instructions in section [Normal (Simple) Updates](Importing-and-Updating-Card-Decks#normal-simple-updates) apply.

After importing the new card deck, Anki should show the following message:
<pre>
Updated 43 of 296 existing notes.
0 cards imported.
</pre>

If this is not the case, the most probable reason is that the cards in your local profile have been modified. In this case, the following steps apply:

* With the new card deck package file (_Ships 1.0.2-Proteus_.apkg), follow these instructions: [Updating Timestamps in a Card Deck](Updating-Timestamps-in-a-Card-Deck).
* With the card deck package file you have just created, follow the instructions for a normal update.

## 1.0.1-Proteus

### Fixed errors

* The Miasmos Quafe Ultra Edition was excluded in the previous version, because I’ve wrongly flagged it as a skinned ship. Hower, this ship indeed has different attributes than the Miasmos.

### Other changes

* A new field was added to the note type: “Type ID”.  
This field is now used as the identifier field (Anki uses the first field for that). Previously the “Ship” field was used, but that would not allow to rename ships (e.g. if CCP slightly changes them) without creating a new card when importing the new card deck.
* A card with the name “Ship” was removed. This card was previosly created by an error in the script that generates the CSV file that is imported into Anki to build the card deck.

### Upgrade instructions

An upgrade from the previous version is not (easily) possible.


***
## 1.0.0-Proteus

This is the initial release, based on the Proteus SDE dump.