## Re-generating cards

If you have great ideas for new cards, it's easy to re-generate the game's card decks. Clone this repo, and head for the *src* directory. There, change the life card / wish lists in the *lists* subdirectories (each line in those files corresponds to one card in the game).

Once you're done, re-draw your cards. run:

    python3 life_card_maker.py

and

    python3 wish_card_maker.py

This will create separate images for each card in the game, saved in the *img* subdirectory.

To help with printing, you can concatenate all cards onto larger images by running:

    python3 life_cards_paste.py

and

    python3 wish_cards_paste.py

The resulting files will be found in the *printing* directory. The output consists of 9 cards per page for the life events, and 30 cards per page for the wishes.

