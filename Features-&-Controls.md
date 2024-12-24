## Deckbuilder 🎴

- Initially fetches all cards available. For performance reasons they are not shown before filtering.
- By pressing a card in the search area, it gets added to the deck and its details are locked.
- Each card is limited to the official max count (restricted cards currently not included).
  - English formats restriction is indicated by an icon in the card search results. 
- Left click a card inside your deck or right click in searched will lock its details.
- Inside the deck zone press ➕ / ➖ on the cards to add or remove them.
- Currently, you can only save a full deck and not refresh while building.
- Currently, deck is only sorted automatically: Eggs -> Tamers -> Option -> Digimon by Level

- Export or import decks with common formats: TTS and Text format of digimoncard.dev
  - the PD format option will provide an array similar to TTS but with the unique card number to identify alt arts.
  - You need to set the correct option when importing.

## Profile 👤

- Rearrangable list of your decks. (Order is saved in browsers local storage) with metrics for color- and level distribution
  - For each you can set a card back and choose 1 card to represent it in the deck list.
- For a quick start, you already have 2 starter decks: [ST-7](https://digimoncardgame.fandom.com/wiki/ST-7:_Starter_Deck_Gallantmon) and [ST-14](https://digimoncardgame.fandom.com/wiki/ST-14:_Advanced_Deck_Set_Beelzemon)
- Edit your safety question and the ingame color scheme. 

## Lobby 🌐
- ! set one of your decks for playing
- See all other players online in a list.
- Connection is indicated in the top left corner.
- Write and read messages in a global chat.
- Filter for friends using the search bar.
- By pressing **invite**, both players are not listed anymore, as long as the invitation is pending.

- *drasilBot* is an experimental AI opponent which can be challenged if free. It is not fully automated, so please refer to [the bot commands](https://github.com/WE-Kaito/digimon-tcg-simulator/wiki/Features-&-Controls#bot).

## Game 🕹️

⚠️Some information might be deprecated (24.12.2024)⚠️

- Initially the starting player is chosen randomly and displayed. Then shuffled cards get distributed.
- Each move is visible to the other player. Leaving the game will notify the opponent.
- Sound effects for each move. Currently no volume settings.
- On inital distribution, mulligan and shuffling SS a loading state will prevent clicks until both clients are synchronized.

- ⚠️Card Details (also found in deckbuilder) offer tooltips on orange ❮Keywords❯, ACE, Attribute & card type.
  - Tooltip explanations have the wiki's rulings pages linked to them. In card's **Details** Tab you'll also find the linked card rulings.

**Instructions:**

### General:
- ```Rematch:``` Send a request by pressing *opponents* **avatar** and declare wheter you want to go first or not.
- ```Surrender:``` Open "Do you really want to surrender" by pressing *your* **avatar**
- ```Chat:``` Starting player and moves are logged automatically. Targeting opponents hand cards will log its id for certain effects.
- ```Mulligan:``` Press **[N]** before moving any cards.
  - Security Stack will also be replaced to follow the rules: Hand is served first, Security Stack second. 
- ```Set Memory:``` Press a count on **memory bar**.
- ```Phases:``` Phases can be advanced by clicking the phase display. In Main Phase you can ```pass turn``` after setting a negative memory.
  - Unsuspend Phase provides an ```Unsuspend all``` button.
  - Automatically proceeds, when: Unsuspend > All cards are unsuspended | Draw > Draw a card | Breeding > Hatching egg or moving cards out of breeding area 

### Hand & Battle Area
- ```Show Details:``` Pressing a **card** will lock the information. (Pressing the full size image will clear details)
- ```Move card:``` Drag **card** to any **field** of *yours*. 
  - Moving to the same stack will place the card on top. Cards will adopt the suspension state of the top card.
  - Hovered cards in BA provide a stack icon that can be dragged to move the whole stack (starting from the icons card to the bottom).
  - Under each card stack there is a small drop zone to move a card directly underneath a stack. 
- ```Digimon Area 6-10:``` Press the **dots** to switch between rows. "**!**" will indicate cards on non-visible row.
- ```Show Inherited Effects:``` Hovering a **card** in ***battle area*** will list the inherited effects of all digivolution cards.
- ```Add card to Security or Egg Deck:``` Drag **card** to **SS/Eggs** and press **⤋** or **⤊** to place it below or on top.
- ```Add card to Deck:``` Drag **card** to either the deck or the deck bottom-zone 
- ```Effect Pointer:``` Drag **card** to *opponents* **battle area** or **security stack** to trigger effect indicator.
  - ```Attack Pointer:``` Triggering the pointer in your main phase with a suspended Digimon will use alternative pointer and trigger...
    -  ```Attack Phases:``` **[When Attacking]** -> **[Counter > Block]** (*must be advanced by opponent*) -> **[Resolve Attack]**
- ```Suspend Tamer/Digimon:``` Pressing *own played* card twice will tilt it and shift color to indicate suspension.
- ```Spawn Token:``` Press the **Hackmon-Chip** to spawn a token card to the first free **Digimon Battle Area**. 
  - By dragging it outside the Main Battle Area, it will be removed from game.
- ```General Effect activation:``` **Right click** -> **Activate Effect🔥** on a card in your BA or Trash to trigger sound, animation & log entry
- ```General Targeting opponent card:``` **Right click** -> **Target Card🎯** in BA, Hand or Trash to trigger sound, animation & log-entry 
- ```Add Modifiers:``` **Right click on DIGIMON** -> **Set Modifiers >>** and change your settings in the Submenu. They will be reflected on the card.
  - Maximum of 6 Keywords. Delete them by clicking on the Tag inside the menu.
  - Reset all Modifiers by **Rickt click** -> **Reset Modifiers**

### Decks & Trash
- ```Draw:``` Press **deck**.
- ```Hatch Digi-Egg```: Press the **Egg-Deck** to send the top card to the **Breeding Area**.
- ```Search Trash:``` Press any **trash** to open its content.
- ```Trash top deck card:``` Press 🗑️↑.
- ```Reveal top card from deck:``` Press **✦**
- ```Send top deck card hidden to security:``` Press **⛊+**
- ```Reveal bottom Deck Card:``` **Right click** on Deck -> **Reveal Bottom Card ↻**

### Security Stack
- ```Reveal top card from Security Stack:``` Press **Security Stack counter**
- ```Search Security Stack:``` Press 🔎. Opponent will be notified!
- ```Trash Top Security Card:``` Press 🗑️▲
- ```Trash Bottom Security Card:``` Press 🗑️▼
- ```Take Top Security Card:``` Press ✋🏻▲
- ```Take Bottom Security Card:``` Press ✋🏻▼
- ```Shuffle Security Stack:``` Press 🔄

---

### Bot

The Bot in Drasil is not completely automated.
It will resolve effects during its own turn.
However, you will need to use the commands below to resolve effects that affect the bot's card.

You can type the commands below directly in the game chat while playing against the bot.

The position X is identified in the following way on the field:
![positions](https://raw.githubusercontent.com/WE-Kaito/digimon-tcg-simulator/main/assets/bot-field.png)

- **security check**: Perform a security check.

- **delete X**: Delete the card at the X position.

- **return bottom deck X**: Return the card at the X position at the bottom of the opponent deck.

- **return top deck X**: Return the card at the X position at the top of the opponent deck.

- **return hand X**: Return the card at the X position to the hand

- **trash digivolution card X Y**: Trash the Y digivolution card, starting from the bottom from the digimon/tamer at position X.

- **trash all digivolution cards X**: Trash all digivolution cards from the digimon/tamer at position X.

- **trash top security X**: Trash top card of opponent security stack.

- **trash bottom security X**: Trash bottom card of opponent security stack.

- **place top security X**: Place the digimon or Tamer at position X at the top of the security stack.

- **place bottom security X**: Place the digimon or Tamer at position X at the top of the security stack.

- **reveal security X**: Reveal the X card of opponent security, starting from the top.

- **reveal top deck**: Reveal the top card of the opponent deck.

- **trash top deck**: Trash the top card of the opponent deck.

- **play reveal X**: Play card from the revealed cards at position X, starting from left.

- **trash reveal X**: Trash card from the revealed cards at position X, starting from left.

- **stun X**: Make the digimon/tamer at position X unable to attack or block for the next turn.

- **cant attack X**: Make the digimon/tamer at position X unable to attack for the next turn.

- **cant block X**: Make the digimon/tamer at position X unable to block for the next turn.

- **cant unsuspend X**: Make the digimon/tamer at position X unable unsuspend.

- **cant suspend X**: Make the digimon/tamer at position X unable suspend.

- **de-digivolve X Y**: De-Digivolve Y the Digimon at position X.
