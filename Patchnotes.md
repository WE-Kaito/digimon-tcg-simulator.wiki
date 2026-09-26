## 26.09.2026

### Features
- **Resolving Effects Indicator** — a new clock button above the emote button lets you signal "Resolving Effects" to your opponent; it shows in both players' event zones, each player's state is tracked independently, survives reconnects/refreshes, and is cleared when leaving, disconnecting, or starting a new game.
- **Option Effects from Hand** — Option cards can now be activated directly from hand: clicking the effect timing starts targeting mode, the card is flipped for the opponent and placed into a free Tamer/Option field afterwards (or you get to pick a slot if none is free). Dual Digimon/Option cards keep using only their Option effect text.
- **Room & Game Links** — custom rooms and games are now URL-addressable (`/game_room/<roomId>`, `/game/<gameId>`), so a room can be shared or re-opened via link.
- **Security Attack Modifiers from Keywords** — standalone Security Attack keywords (e.g. "Security Attack +1", "S.Atk -1") are now converted into numeric Security Attack modifiers, summed across main and inherited effects, and combined with manually set modifiers instead of showing as keyword badges. Partition (...) and Decoy (...) keywords are shown as compact labels.

### Fixes
- **Custom Rooms** — major rework of custom room handling: rooms are limited to two unique users, the host gets a two-minute reconnect window, expired rooms are destroyed and remaining players redirected, kicked players can't rejoin, creating a new room destroys your previous one, and stale join/update events no longer interrupt the transition into a game. Start Game now validates that both players have an open lobby session.
- **Slow Deck Switching** — changing the active deck now updates immediately in the UI and is persisted in the background; if saving fails, the previous deck is restored with an error message. Quick Play, invites, and joining games are disabled until the backend has confirmed the selected deck, so you can no longer enter a game with the old deck.
- **Trash Viewer** — the trash dialog no longer closes automatically after moving a card from the trash to the field; it only closes once the trash is empty.
- **Effect Targeting Drop Zones** — clickable effect-target prompts are now queued and resolved one after another instead of overlapping; the attacking Digimon is pinned as the effect source during [When Attacking] so hovering a target no longer replaces the attacker's details, and nested drop targets no longer process the same drop multiple times.
- **Online Player Count & Lobby Sync** — the online counter and player list are calculated from the same set of open, authenticated sessions, closed or duplicate connections no longer inflate the count, presence is reconciled every 30 seconds, and lobby heartbeats are now sent independently every 10 seconds; timed-out connections are closed properly.
- **Deck Builder Trait Filter** — the Trait filter now uses exact (case-insensitive) matching per trait, so searching "Dragon" no longer matches "Dragonkin".
- **Editing Decks from /test** — saving changes in the deck builder now refreshes the cached deck, so /test uses the updated deck instead of stale data; you stay in the editor after saving and only return to /test via Back.
- **Game & Test Page Sizing** — /game and /test now fit the browser viewport with a shared responsive layout: no more horizontal scrolling to see cards, controls and deck previews scale with the window, and chat and card details scroll independently.

---

## 27.08.2026

### Fixes
- **Custom Rooms** — fixed players getting stuck in a custom room or having lobby buttons locked after a join attempt: leaving now works even if the room was already cleaned up, and the password dialog no longer leaves the lobby in a loading state.
- **Lobby Chat Load Time**
- **Statuses on Security Cards** — cards placed into either security stack now have all temporary statuses (SICK, TAUNT, IMMUNE) and modifiers (DP, Security Attack, keywords, colors) cleared, and no longer inherit modifiers from the top security card.
- **Auto Keyword Detection** —  only triggers on "Digimon" and "Digimon/Option" cards; parameterized keywords like Succession ([Jupitermon]) are now displayed as just "Succession".
- **Effect Trigger Buttons** — trigger labels such as [On Play] that appear nested inside another effect's text (e.g. Homeros) are no longer turned into separate clickable triggers.

---

## 24.08.2026

### Features
- **Effect Targeting** — reworked effect targeting: card details now show clickable effect timing labels ([On Play], [When Attacking], [When Digivolving]), which start a red targeting cursor for selecting a single target. Target/source highlights, arrows, animations, and game-log messages are synchronized between both players, inherited effects are attributed to their source card (e.g. "is using Koromon to target…"), and targeting can be cancelled via Escape, right-click, or clicking empty space.
- **Auto-detected Keywords** — the modifier menu now auto-detects keywords from the card text; keywords from inherited effects are placed on the top card of the stack.
- **Immune Marker** — cards can now be marked/unmarked as "immune" (⛊₊) via the modifier menu.
- **Player Status Display** — the lobby player list now shows what each player is doing (in lobby, in game room, in match, building decks, testing a deck), updated automatically when switching pages.
- **Invite Rework** — "Invite to Play" buttons next to players in the lobby list, pending invites can now be cancelled (both from the list and the chat context menu), and cancelling clears the notification on the invitee's side.
- **Mute Blocked Users** — messages from blocked users are hidden in the global lobby chat, room chats, and restored chat history (server messages stay visible). Blocking yourself is no longer possible.
- **Dual Card Modifiers** — the Set/Clear Modifiers actions are now available for dual-typed Digimon/Option cards.

### Fixes
- **Quick Play** — the Quick Play button works reliably again: matching is attempted immediately when a player queues (instead of waiting for the 30s scheduler), the queue count updates instantly for everyone, closed/duplicate sessions no longer inflate the queue, the searching state is confirmed by the server, and you won't be matched against your previous opponent when someone else is waiting.
- **Game Reconnection & Lobby Return** — major rework: direct navigation to /game without a confirmed game is blocked, disconnected players can only reconnect during a two-minute grace period, the "RETURN TO GAME" option disappears once a game was surrendered or ended, and stale game/lobby state is cleared when leaving, being kicked, or failing to rejoin.
- **No Rematches After Surrender** — surrendered matches are properly destroyed on the server and can no longer be rejoined or rematched via the old reconnect button.
- **Online Player Count** — the lobby's online counter now counts distinct players correctly (no more double-counting during lobby↔game transitions) and updates immediately instead of only every 5 seconds.
- **Modifier Menu Layout** — the keyword list is now vertically scrollable, no longer overflows horizontally, and the menu height adapts to the viewport; background scrolling is disabled while it is open.
- **Deck Test Page Crash** — fixed a crash ("destroy is not a function" / black screen) when opening the deck test page.

### Cards & Content
- fixed a second Jellymon sleeve copying the first one
- Added Wankomon & Pristimon by **Drak**
  -> With these final contributions, he is stepping away from the project. His artwork shaped the visual style of Drasil's customization. Thanks for all the original art!

---

## 19.07.2026

### Features
- **Online Player List in Lobby** — the lobby now shows a live list of players currently online.
- **Direct Game Invites** — invite a specific user to a game directly from the chat/context menu and main menu.
- **Chat Timestamps** — lobby chat messages now display timestamps.
- **Taunt Feature** — cards can be marked/unmarked as "taunted" (💢) via the modifier menu, with new UI and test coverage.
- **Stun Tamer Feature** — Tamer cards can now be marked/unmarked as stunned (SICK) from the context menu.

### Cards & Content
- **New card API field support** — added handling for `assembly`, `dualEffect`, `optionCardColourRequirement`, and `optionCardEffect` fields in card details/deckbuilder.
- **Token cards added:** — Kotenken and Paishu + new token artwork (incl. Hinukamuy) by [765Nanami](https://x.com/765Nanami).
- **Avatars added:** — Chiropmon and Pristimon by Drak.
- **Sleeves added:** — Over 20 new artworks by Drak, Tico and gigadrillx.
- **Modifier keywords added** — Ascension, Decode, Engage, Fragment, Guard, Ice Clad, and Progress added to the modifier menu.
- **Traids added:** — BEATBREAK, DATA SQUAD, Game, Glowing Dawn, Social, and Tool.
- **Keyword tooltips added:** — added tooltip descriptions for Ascension, Detach, Engage, and Guard.
- **Updated restriction list** — updated restricted cards list for deck state check.

### Fixes
- **WebSocket synchronization** — significant rework of game WebSocket/board-state handling to fix game-state desync bugs.
- **Unsuspend-all fix** — the "unsuspend all" action no longer unsuspends Digimon marked as SICK/summoning sick.
- **Misleading import message** — corrected the deck import feedback message and related logic.

### Developer / Infrastructure
- **Python dev script** — added `run.py`, `docker-compose.dev.yml`, nginx config, and updated Dockerfiles + docs to streamline local development.
- **Removed hardcoded vite proxy target** - Add env `VITE_PROXY_TARGET` (e.g. `http://your.ip:8080`)

---

## 03.04.2026

- _Digimon/Option_ cards should now be searchable in Deckbuilder and are now treated as _Digimon_ ingame.

---

## 30.01.2026

- fix crash when right clicking cards in link fields
- remove limit for dp and sec attack modifiers

---

## 20.01.2026

- fix "Training" action, add 2 sleeves (moved Negamon to Eggs)
- This release refactors the server board state tracking. "Randomly rerolled turns" should decrease significantly. Real user feedback is needed to verify. 
  However, occasional "missed" actions might still occur and need a page refresh, since the client does not verify whether the server received a message or not.

---

## 17.01.2026

- enable "EX11-027" 50 card rule in deckbuilder
- add report functionality to global chat messages
- fixed style of global chat messages to allow selecting the text
- add more sleeves and avatars

---

## 02.01.2026

- fixed a game breaking bug when putting a card to your deck
- removed a bugged check that prevented you from using the app when you delete all possible decks including your active one. Removing active deck will also automatically pre-select another
- fixed display of attack indicator to own security
- fixed deck imports including BT22-079 & EX9-048
- fixed DP calculation

- replaced "...id" when moving hidden cars that might be needed for certain card effects by a marker context option for opponent cards (invisble to them and will automatically be removed when putting to a deck or when reordering hand)
- replaced the EN/JP format tags based on the wiki's card information by a live check with the current ban list. New states (ready / includes restricted cards / not full) are now displayed.
- There is a new option on creating a room "apply restrictions" and games cannot start when the chosen deck is not full or not compliant with applied restrictions.
- Decks can be saved partially with at least 1 card.
- Egg Cards now have a separate Sleeve that can be selected.
- moderators can now remove messages from global chat
- minor styling changes

---

## 04.11.2025

- added Hinakamuy token
- added Context Menu actions to cards in Security Stack (activate, target, flip)
- potential fix for lobby cleanup logic

---

## 02.11.2025

- Fixed getting stuck in BOOTING.
- Improvements to the Lobby's random disconnects.
- Fixed the cause of crash-inducing server usage spikes by refactoring timers and quick-play queue in the backend.

🛈 Needs to be tested in production. It might need some more adjustments.
<br> 
<br> 
- Global chat is now persistent up to 500 messages.
- Reimplemented button functionality for dropping a card to the security stack with new UI.
- Top trash card is now draggable again.
- Tokens are now persistent.
- Replaced Tokens of WarGrowlmon, Taomon and Rapidmon by the ones from [765Nanami](https://x.com/765Nanami)
- Traits and modifier keywords updated.
- Moving a Stack now sends only one log message containing all cards.
- Fixed dragging a stack on touch devices when using the toggle.
- Swapped position of Attack Timing buttons.

<br> 

- Fixed an issue of discord's api cutting many reports.
- Moderators are now able to suspend accounts on the page.
- Moderators are now able to send messages to all chats, like announcing a restart.

---

## 24.08.2025

- new feature: blocking users on profile page
- change password now also available on profile
- EX10 now from usual source (trade-off: some images are missing but the card data is complete)

---

## 15.08.2025

- add temporary source for EX10 (some card details might be incomplete or differ)
- prevent simultaneous mulligan break game start

---

## 01.08.2025

- fixes for instability and performance ongoing
- - mulligan now waiting for both players to prevent mismatching board states
- - refreshing / reconnecting will now always copy the whole board state of the opponent
- - all backdrop-filter styles removed
- Add additional digimon battle area fields: 9 to 16.
- Quick start interval increased from 7 to 30 seconds + counter for people in queue

previous undocumented changes:
- fixed search my digivolve cost in deckbuilder
- added test mode 
- added drop sections around security stack and remove context menu options

---

## 31.05.2025

Game:
- New design and fixed mobile view. (Not sure about the performance)
- All main fields are now visible but reduced to 8 for their additional Link fields. 
- Each card has now a state to track if it's face-up or face-down (including Hand). If not in SS the owner can still see its details.
- Draggable top trash card.
- Report Button: Reason and the chat history will be sent to the discord mods.
- Updated tokens (with original art by [765Nanami](https://x.com/765Nanami)). The button now opens a dialog similar to the restart options. Hovering the buttons shows them in details.
- Added visual effect modifier to mark cards that _can't be interacted with_ 
- ingame settings: Toggle for dragging Stacks, Background Color, Details (full, inherited/linked only, no picture)
- Sending to security is now inside Card's Context menu.
- Egg deck behaves like main deck.
- For better handling of big stacks, you can inspect each field and open it as a dialog.
- Basic Emotes (original digimon emotes welcome)
- Draggings cards is now visually simulated.

Deckbuilder:
- New design and layout.
- now deck and name are consistently saved when reloading the page
- Added search options for Appmon.

Lobby: 
- New home route! Removed the main menu and separated Decks from Profile Page.
- New design and responsive layout.
- Quickplay
- Room creation (+ password)  
- Profile's Deck preview in lobby

Improved Card Details and added link info + all traits and keywords up to BT22 should be correctly marked.

Remaining Profile sections remains untouched for now.

---

## 15.07.2024

- fixed auto-progressing multiple phases when triggering multiple times (e.g. hatching two eggs).
- fixed particle bugs by reverting to old version
- added Tokens: Familiar, Volée & Zerdrücken 

---

## 09.06.2024

**Added:**
- Bot: Since the last update bot players using a Beelzemon deck were implemented by [@allesandrostagni](https://github.com/alessandrostagni). Check the [controls](https://github.com/WE-Kaito/digimon-tcg-simulator/wiki/Features-&-Controls#lobby-)!
- Sound bar:
  - Mute/Unmute all SFX on click.
  - "Radio" with 2 (automatically shuffled) Playlists and most functions you would expect from a player.
    - 12 Tracks by [@SadGatomon](https://www.youtube.com/@SadGatomon) and 20 original tracks created with AI.
- Color Modifier: Add up to 3 colored dots above cards to indicate how the card is treated.
- Security Stack Tooltip: See the card stack with face up cards, to enable BT18. 
  - Arrow buttons (send face up) added accordingly
- some new avatars and sleeves

**Fixed:**
- Console errors (keys, uncontrolled -> controlled, etc...)
- Mobile view on Sleeve/Deck Image Modals.
- Fetching of cards in Deckbuilder
- Mother D-Reaper now treated as digimon (dp & modifiers)
- Possibly fixed random application crashing, but could not reproduce for testing

Dev:
- Some code refactorings, updated dependencies.
- Updated Readme

---

## 10.05.2024

- Activate / Target inside trash
- DP now permanently shown & modifiers on tamers "BT12-092", "BT17-087", "BT13-095", "BT13-099"
- Level and ACE are now highlighted on cards on the board
- Added Keyword Tags to Modifiers
- Updated sleeves: Default back in all colors and some new ones by Drak
- Added Vortex Warriors and Dragon of Courage as starter decks for new accounts.
- minor fixes

---

## 20.04.2024

- Add fallbacks for deleted cards that where previously in your deck. 
  - From now on, cards should still be saved in the DB when they get deleted in API.
- Add Modifiers: DP and Security Attack.
- Update traits (SoC, LIBERATOR and Vortex Warriors).

---

## 14.04.2024

- Fix infinite loading in game (some deck matchups)
- Add deckbuilder link-button to profile

---

## 12.04.2024

- Added multiple tokens
- Added inherited effects card to card details.
- Loading state should now be reset correctly when refreshig / starting new game
- Prevent rejoin option if a previous opponent is still ingame
- minor adjustments

---

## 27.03.2024

- Game start should be more reliable now.
- Fixed scrollbars
- Textinputs in Deckbuilder's search form will only search after a moment without input to fix the performance issue.
- Fixed minor issue where specific cards would break the details view. (thx maquinas07 for pointing it out and provide fix)
- If you enter Lobby without an active deck and set it there, the page will now reload to prevent confusion about empty player list.
- second Leviamon replaced with Plesiomon card back

---

## 27.02.2024

- Added alt art filter to Search
- Removed submit search button, it is now searching on change.
- prevent duplicate bug in the search
- Fallback image now working on trash
- enabled targeting own cards
- Reworked Decks in Profile
  - Reorder them by dragging. (order is saved in your browser's localstorage)
  - Choose Sleeve for each deck.
  - Choose Deck Image from the cards in your deck.
  - Indicator wether EN and JP format is allowed (requires saving/updating existing decks to work) as preparation for Lobby rework at later date.
  - Active Deck is now chosen in Lobby.
- 11 new Sleeves by Drak

Thx to Rustywolf for joining in investigating problems and fixing minor issues. Most important:
  - Added Mute button on invitation dialog to prevent spamming
  - fixed sound effect triggering for each card in a stack when a stack is moved

---

## 10.02.2024

- Added Button to hide hand
- Added the ability to reconnect, if your opponent is still ingame. If so, Button will be displayed in the Lobby.
  - If a previously disconnected opponent returns, game state will be synchronized (log excluded)
- Added population as lobby header (users ingame + in lobby)
- Removed "opponent left" dialog
- fixed vulnerability in registrations safety question
- (experimental) code cleanup (needs to be tested in deployment if this fixes crashes / lowers server load)

- in previous hot fix fallback case for missing alt art cards was added.

---

## 28.01.2024

- Fixed update logic: All moves are now a "single command" instead of sending the whole board. This should increase performance and greatly reduce desyncs, compared to last patch. (most critical technical debt 🎉)
- Added loading times for initial distribution, mulligan and shuffling security stack until all data chunks have loaded for you / your opponent.
- Added alternative _Attack_ Pointer for general declarations (+ it will now correctly interrupt). 
  - 🛈 If it's your main phase, a suspended Digimon will set attack phase to [When Attacking] with old style.
- Added general (logged) effect activation on right-click menu to own cards. (unlike attack pointer, chained activation not optimized yet)
- Added general (logged) targeting effect on right-click menu to opponent cards. 
  - 🛈 Opponent's hand cards will log the end of their id. (to prevent cheating some effects, sending cards from hand to either trash or deck will also have their id logged)
- Fixed logic for offline-icon on name.
- Cards with missing images available in deckbuilder, using the default cardback image. (Filtered them before to exclude broken alternative art cards)
- Fixed display of settings in profile.

---

## 23.01.2024

- Added Phases (can be skipped by clicking it): 
  - Unsuspend Phase shows an "Unsuspend all"-Button. Ends automatically when no card is suspended.
  - Draw Phase ends automatically after Drawing.
  - Breeding Phase ends automatically after hatching or moving cards out of breeding area 
  - Main Phase: Pass Turn on click (only with negative Memory)
- Added "Phases" after indicating attack:
  - Attack can only be initiated in own turn with suspended Digimon (unsuspended digimon will notify player, exception: BT12-083; Effect Pointer will come next Patch)
  - "When Attacking" => "Counter > Block" (must be resolved by attacked player) => "Resolve Attack"
- Added icon next to name, if connection is lost.
- Added color scheme settings for ingame background to Profile Page
- When requesting a rematch, you now propose who goes first.
- Some Sleeves got updated by Drak + 2; Added 6 Avatars.
- Taking cards from SS will not be shown in log
- Card information is now distributed in chunks all the time. Hopefully it fixes the bug that disconnects some users when entering game, without changing anything for others.
- Fixed Card limit calculation in deck edit & display for 5+ of the same card
- Fixed Cards not updating since last patch without manually deleting local storage
- Fixed search form not clearing and renamed number and name placeholders, so it won't be recognized as credit card inputs
- Replaced unsuspend sound (also, unsuspend and suspend sounds were switched for a while)
- Fixed Dividers in Types

---

## 01.01.2024

- Fixed bugs in card details and avatar reset.
- Tamers can be suspended anywhere in stack.
- Text import now ignoring title line when importing from dev
- Changed scaling / scroll behavior of Game page. (For easier implementation expand/collapse chat was removed. Mobile should now work for most)
- Added Security Stack buttons back in for touch devices.
- Added Clear button to deckbuilder's search form.
- Added restriction marker for searched cards. (eng format. Nothing final and may be incorrect)
- Minor changes to cards in Deckbuilder (+ highlighted cardnumber on big image).
- Back button on Deck Edit page now takes you back to profile.
- You can now reload on Deck Edit page without "breaking" the cards.
- experimental prevention of empty decks and cards not loading. (Can hardly test fixes for bugs I cannot recreate 😟)

---

## 24.12.2023 🎄

- Replaced the Tamer/Delay zones by 5 small regular fields.
- Moved the Security Stack Buttons to right-click menu, to make space for the avatar and potentially new features. 
- Implemented new card data provided by [Digimoncard.app](https://digimoncard.app/)
  - origin is the [wiki](https://digimoncardgame.fandom.com/wiki/DigimonCardGame_Wiki), so if you notice wrong informations, just correct it there and wait for next auto update
- New Card Details aiming for more accessibility
  - "Trivial" data is now found in the Details-Tab, to make space for the effects.
  - Written out colors
  - Tooltip will inform you about the Type, Attribute, ACE-Overflow and `<Keywords>` of a card
  - Rulings of a card linked in the Details and Keyword Rulings in tooltip.
- Adjusted Deckbuilder
  - Filter by multiple colors, illustrator, effect text and ACE. (traits should now work as intended, too)
  - Export decks to PD (TTS but with unique card numbers for alt arts) and Text (for import: no deck title and select Text) format.
  - To fix the view on phones and screens < 1080p the Deckbuilder is now responsive and fills out the whole screen.
- Added 9 more card sleeves by Drak.
- Minor visual adjustments and technical fixes. (Might broke ingame mobile view more)

From now on patchnotes are found here.

---

## 31.10.2023

- Choose one of 32 card sleeves made by Drak 
- 10 more avatars by Tortoiseshel
- Replaced menu background pictures with [particles.js](https://particles.js.org/)
- Added Password Recovery with a safety question. _Make sure using a secure question! You can change it on profile page. 
- Fixed buttons in deck list and the deckbuilders layout in mobile view
- Right click on a hand card to reveal it
- Right click on the details card image to open it in a new tab
- Suspending is now done with a real double click instead of clicking the locked card again
- Timer and Auto-Redirect removed from game and adjusted box size, not blocking the battle area.
- Mulligan and other actions should not be able to alter the position of opponents cards anymore.
- trying again: prevent broken deck data. also deleted broken decks from the database
- minor adjustments like: scroll-bars on Firefox, slightly bigger bottom-deck zone and effect text

---

## 15.10.2023

- Card stacks now draggable (Tamers excluded for now)
- New drop-zone at stack-bottom
- New drop-zone below deck. Directly drop cards to top/bottom
- First right-click menu option on deck: Send bottom card to reveal
- Avatars are replaced by 20 sprites made by Tortoiseshel (withtheewill)
- ❌ / ➕ - Buttons on hovered cards in Deckbuilder
- droppable zones now marked when dragging cards or stack to trash / deck (bot/top) / card stack (bot)
- Log: Memory now shown as [old ➟ new], added Shuffle of security Stack
- wider Deckbuilder
- max username length now at 16 characters
- minor fixes