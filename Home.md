# Digimon TCG Simulator: **Features**

## Deckbuilder 🎴

- Initially fetches all cards available. It is recommended to only add cards after filtering.
- By pressing a card in the search area, its details are locked.
- Drag Cards to your deck. Each card is limited to the official max count (restricted cards included).
- Pressing the card inside your deck zone will remove it.
- Currently, you can only save a full deck and not refresh while building.
- Currently, deck is only sorted automatically: Eggs -> Tamers -> Option -> Digimon by Level

## Profile 👤

- Edit decks by pressing on it. Deck is colored by the most prevalent color.
- Set your avatar and active deck.
- For a quick start, you already have 3 starter decks: [ST-7](https://digimoncardgame.fandom.com/wiki/ST-7:_Starter_Deck_Gallantmon), [ST-9](https://digimoncardgame.fandom.com/wiki/ST-9:_Starter_Deck_Ultimate_Ancient_Dragon) and [ST-14](https://digimoncardgame.fandom.com/wiki/ST-14:_Advanced_Deck_Set_Beelzemon)

## Lobby 🌐
- ! *to access you have to set an **active** deck first!*
- See all other players online in a list.
- Connection is indicated in the top left corner.
- Write and read messages in a global chat.
- Filter for friends using the search bar.
- By pressing **invite**, both players are not listed anymore, as long as the invitation is pending.

## Game 🕹️

- Initially the starting player is chosen randomly and displayed. Then shuffled cards get distributed.
- Each move is visible to the other player. Leaving the game will notify the opponent.
- Sound effects for each move. Currently no volume settings.

**Instructions:**

### General:
- ```Rematch:``` Send a request by pressing *opponents* **avatar**
- ```Surrender:``` Open "Do you really want to surrender" by pressing *your* **avatar**
- ```Chat:``` Press the **side bar** to open ingame-chat, close it by pressing the arrows on the top.
  - Starting player and each move of a card is also logged in the chat.
- ```Mulligan:``` Press **mulligan** before moving any cards. Opponent's move will also cancel mulligan.
  - Security Stack will also be replaced to follow the rules: Hand is served first, Security Stack second. 
- ```Set Memory:``` Press a count on **memory bar**.

### Hand & Battle Area
- ```Show Details:``` Pressing a **card** will lock the information. (Pressing the full size image will clear details)
- ```Move card:``` Drag **card** to any **field** of *yours*. 
  - Moving to the same stack will place the card on top. Cards will adopt the suspension state of the top card.
  - By dragging cards to **Deck/Egg Deck/Security Stack**, arrow-buttons will appear, to put it to the top/bottom.
- ```Digimon Area 6-10:``` Press the **dots** to switch between rows. "**!**" will indicate cards on non-visible row.
- ```Show Inherited Effects:``` Hovering a **card** in ***battle area*** will list the inherited effects of all digivolution cards.
- ```Add card to deck:``` Drag **card** to **deck**, **egg-deck** or **security** and press **⤋** or **⤊** to place it below or on top of your deck.
- ```Attack:``` Drag **card** to *opponents* **battle area** or **security stack** to trigger attack indicator. 
- ```Suspend Tamer/Digimon:``` Pressing *own played* card twice will tilt it and shift color to indicate suspension.
  - In the Tamer area, Digimon are attached to the last set tamer and cannot be suspended.
- ```Spawn Token:``` Press the **Hackmon-Chip** to spawn a token card to the first free **Digimon Battle Area**. 
  - By dragging it outside the Main Battle Area, it will be removed from game.

### Decks & Trash
- ```Draw:``` Press **deck**.
- ```Hatch Digi-Egg```: Press the **Egg-Deck** to send the top card to the **Breeding Area**.
- ```Search Trash:``` Press any **trash** to open its content.
- ```Trash top deck card:``` Press **↱**.
- ```Reveal top card from deck:``` Press **👁️+1**
- ```Send top deck card hidden to security:``` Press **⛊+1**

### Security Stack
- ```Reveal top card from Security Stack:``` Press **Security Stack counter**
- ```Search Security Stack:``` Press 🔎. Opponent will be notified!
- ```Trash Top Security Card:``` Press 🗑️▲
- ```Trash Bottom Security Card:``` Press 🗑️▼
- ```Take Top Security Card:``` Press ✋🏻▲
- ```Take Bottom Security Card:``` Press ✋🏻▼
- ```Shuffle Security Stack:``` Press 🔄
