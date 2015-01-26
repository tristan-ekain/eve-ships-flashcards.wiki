## Timestamps?

Each card in Anki has a timestamp. Whenever a card is modified, the timestamp is set to the current time. The most frequent modifications to cards are:

* Changing the contents of a card.
* Modifying the "note type" of a card, like adding/removing a field or changing field order.

This not only applies to the card in a user's profile, but also to cards that were exported into a card deck package.

## Timestamps During Import

During the import of a card deck package into a user's profile that already contains cards, Anki attempts to merge changes if it finds that a imported card already exists. In that case, it compares the timestamps of both cards, and if the imported card has a newer timestamp than the already existing one, it updates the existing card. Otherwise the existing card is left unmodified.

## Where is the Problem?

If the user modified his cards at a later time than the provider of the updated card deck package, then Anki will not import any changes. The only way to fix this is to rebuild the card deck package with newer time stamps. The process to do that is a bit long, but it works reliably:

* Open Anki, and create a new profile. This profile is only needed temporarily; you can delete it afterwards.
* Import the card deck package into this profile. This will always succeed as the profile does not contain any cards yet.
* Add a field to the note type and immediately remove it again. See [Modifying the Note Type](Modifying-the-Note-Type) for instructions. This will first add a new field to each card, and then remove it again, and is the quickest way to modify all cards at once.
* Export your cards into a card deck package:
    * Select _File -> Export..._.
    * Set _Export Format_ to "Anki Deck Package".
    * Set _Include_ to "All Decks".
    * Uncheck _Include Scheduling Information_.
    * Check _Include media_.
    * Click _Export..._ and save the file.

The cards in the resulting card deck package now have timestamps that are newer than those of any cards in your profile(s). During an import Anki will thus merge the updated cards into existing ones.