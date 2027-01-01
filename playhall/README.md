# Playhall

**Game rooms for friends: a host opens a room, some people play, and everyone else pulls up a chair and watches.** It runs in the browser, with thirty-two games, from chess and Hearts to a WW2 hidden-role game, a camera table for any real board game, voice and video, a chat for the players and a separate one for the people watching, and leaderboards that keep score over weeks and months.

Most online games give you a match against a stranger. Playhall is closer to a games night: a room that stays open, people drifting in, a queue for the next game, and a running argument in the corner about who should have played d4. The host decides who plays, who waits and what the people watching may say, and the scores carry on from one evening to the next.

![A chess room during a game, with the side panels opened out: the players on the left, the board, the table chat on the right with Alex and Sam talking about the opening, and three people watching in the strip at the bottom](images/01-hero.png)

*Sam (White, and the room's host) against Alex in a game with no clock. Three people are watching; Kai's ring in the watchers' strip means he's asked for the next seat. Sam has opened the players panel and the chat out (during a game they shrink to make room for the board until you open them). The players' chat says they can't read what the watchers are saying until the game ends.*

---

## At a glance

| | |
|---|---|
| **Rooms with roles** | A host, players in seats, and everyone else watching; a queue for seats; who plays the next game |
| **Thirty-two games, and any board game** | Board games, card games with play chips, word and deduction games, a toy battle and a hidden-role game, for one to eleven players, all drawn from one set of boards, pieces, cards, chips and dice. The camera table plays any real board game over a camera |
| **Computer players** | Bots for every game but the camera table, so two people can fill a five-seat Ship2Shore table or one can practise Four in a Row; AI players in Ship2Shore, Hold'em, Manor Mystery, Clue Words, What Am I? and Fill the Blank, run by a language model on the admin's own server; they play from their own seat's view and never count for the leaderboards |
| **Screen sharing** | New: the host can share a window or browser tab with the table from their browser. Not yet tried with a real screen |
| **Two conversations** | The table, which everyone reads, and the gallery, the watchers' own chat that players can't read during a game |
| **A room that gets out of the way** | Every panel around the board expands, shrinks or hides; three layouts; works on a phone |
| **The host's rules** | Who may sit down, what happens after each game, a move timer, an optional delay for watchers, who may write where, private rooms with a password, removing people |
| **Tournaments** | Knockout, round robin or Swiss for the two-player games: Playhall pairs the players, opens every game's room and keeps the table |
| **Points and leaderboards** | 3 for a win, 1 for a draw or second place; weekly, monthly and all-time tables; every player's record, head-to-heads and replays |

---

## Rooms, players and people watching

Anyone with an account can open a room, pick the game from a searchable list (type part of a name, or filter by how many are playing), choose a time control, and decide whether it shows in the lobby or only to people with the invite link. The lobby shows each room's game, who's playing, how many are watching, and whether there's a free seat.

![The lobby: rooms in play and rooms waiting for players, each with its game, host and seats, and the form for a new room listing every game](images/02-lobby.png)

Inside a room there are three roles. The **host** runs it, and can play too. **Players** are whoever is sitting in the game's seats. Everyone else is **watching**. A watcher who wants to play asks for a seat and joins a queue; when a game ends, the host's rule decides who plays next: the same players, the winner stays and the next in the queue takes the other seat, or both rotate out.

You can come in as a guest with just a name, straight from an invite link. Guests can watch, and play if the host allows it; hosting a room needs an account.

---

## The table and the gallery

Watchers talking to players spoils games like chess, so every room has two chats. **The table** is the players' conversation: everyone can read it, and watchers can write there between games. **The gallery** belongs to the people watching: they can say "he's about to blunder the knight" without the player hearing it, because players can't read the gallery until the game is over. The host can relax either rule.

![The same game from Priya's seat in the gallery: the Social layout with the watchers big, Kai marked as wanting a seat, and the gallery chat with Priya and Lee predicting Alex's next move](images/03-watching.png)

*Priya is watching in the Social layout, which gives the watchers more room. Her gallery chat is open; the Table tab shows two messages she hasn't read yet.*

**Voice and video follow the same split.** Players talk at the table; watchers talk among themselves in the gallery and can listen in at the table. Everyone joins muted, with open mic or push to talk, a ring around whoever's talking, and a volume (or "silence for me") for each person. Players' cameras appear on their seat cards; watchers' cameras appear in the gallery strip if the host allows it. When a game starts or ends, who may talk and show their camera changes at once. If the host has set a delay for watchers, they don't get the players' voice or video during play, since live media can't be held back. All of it runs on a self-hosted media server (LiveKit) behind Playhall, so no call goes through anyone else's service.

**Transcripts**, if the host turns them on, write what people say in voice into the chat as "said" lines, so the chat keeps a record and anyone who can't hear can follow. Everyone in voice sees a clear notice while it's on. Speech goes to a speech-to-text server on the same machine, and only the text is kept, never the audio.

---

## The games

**Chess** is checked move by move on the server, so nobody can play an illegal move or touch the other side's clock. It has clocks with increments (one minute up to fifteen, or none), draw offers, resigning, promotion, and every way a game can end: checkmate, stalemate, running out of time, repetition and the 50-move rule. The board is lichess's open-source chessground, and it flips round for the player with Black.

When a game ends, the room shows what it meant: the points each player won, their new totals and rank, and their record against each other.

![A finished game: Priya has mated Lee in four moves, and the card shows +3 and +0, where they stand, their head-to-head, and the buttons for the next game, a rematch, the replay and the leaderboard](images/04-result.png)

*A four-move mate. Priya takes 3 points and moves to 119, second in the all-time table; she leads Lee 9 to 5 over their games together.*

**Four in a Row** is the first game built from Playhall's shared kit of boards, discs and player colours, which the games still to come will use too, so they look like one set. Hovering over a column shows where your disc would land, discs drop with a short animation, and the winning four are ringed.

![Four in a Row against a computer player, Sam to play: the frame with amber and teal discs, and a faint amber disc showing where Sam's next one would land](images/05-four-in-a-row.png)

**Checkers** is English draughts. Captures are compulsory, so the board only offers a capture when there is one, and a piece that can keep jumping must: you click each landing square in turn. A man that reaches the far row is crowned and then moves backwards too.

![Checkers against a computer player, Sam (Black) to play: Sam has picked up a piece and the square it can move to is marked; White's last move is highlighted](images/13-checkers.png)

**Snakes and Ladders** and **Ludo** are for two to four players and bring in the dice: always rolled on the server, never in anyone's browser, so nobody can load them. Snakes and Ladders has its own drawn snakes and ladders and needs an exact roll to finish on 100. Ludo follows the usual rules: a 6 to bring a token out and another roll after a 6, rivals sent back to their yard (except on the starred squares), and an exact roll to get home. In both, everyone gets a finishing place, and second place earns a point.

<p>
<img src="images/14-snakes.png" width="49%" alt="Snakes and Ladders with Sam and two computer players a few rolls in, Sam to roll">
<img src="images/15-ludo.png" width="49%" alt="Ludo with Sam and three computer players, tokens out on the track and the rest still in their yards">
</p>

**Sea Battle** is the first game with hidden information. Each player's fleet is laid out at random (shuffle until you like it, then press Ready); you only ever see your own ships and the results of the shots, red for a hit and white for a miss, and people watching see the shots alone until the game ends and both fleets are shown.

![Sea Battle from Sam's side against a computer player: Sam's fleet on the left with the bot's hits, the Carrier and Battleship sunk, and the enemy waters with Sam's shots on the right](images/16-sea-battle.png)

The five ships are drawn for Playhall: a carrier with its flight deck, a battleship with three turrets, a cruiser, a submarine and a destroyer. You can place them yourself: click a ship to pick it up, turn it, and a shadow shows where it would go, red if it won't fit. Or press Shuffle for a random layout.

![Placing a fleet: the Battleship picked up, its red shadow showing it would overlap the Carrier, and the buttons to choose a ship, rotate, shuffle or say you're ready](images/17-sea-battle-placing.png)

**The card games** share one deck design, a card back with the Playhall mark, and chips that always show their amount, and they use play chips only: nothing to buy and nothing to cash out. **Blackjack** is one to seven players against the house over a session of 5, 10 or 20 hands, most chips at the end winning (a game on your own is practice and doesn't count). **Texas Hold'em** is a sit-and-go for two to eight: everyone starts with the same chips, the blinds double every few hands, side pots look after short stacks, and the last player with chips wins. **Colour Clash** is our own colour-matching card game in the four player colours. In all three, your cards are hidden from everyone else, people watching included.

<p>
<img src="images/18-blackjack.png" width="49%" alt="Blackjack, hand 2 of 10: the dealer's 10 showing and a face-down card, Sam on 10 deciding whether to hit or double, Ada (bot) on 19 and Bram (bot) on 14">
<img src="images/20-holdem.png" width="49%" alt="Texas Hold'em with six players after the flop: three shared cards, Sam's pair of nines face up and the bots' cards face down, two bots folded, and the buttons to fold, check, bet or go all in">
</p>

![Colour Clash with three computer players: their card counts across the top, the draw pile and a Wild draw four in play (violet chosen), and Sam's hand of twelve with the one card that fits raised](images/19-colour-clash.png)

**Hearts** is the classic trick-avoiding game for four: pass three cards, follow suit, and avoid taking hearts (a point each) and the queen of spades (13), unless you take every one of them and shoot the moon.

**Poophead** is the shedding game many people know by a ruder name (it's also called Palace): three cards face down, three face up and three in hand, play equal or higher or pick up the pile, 2s reset it and 10s burn it, and the last player left holding cards is the Poophead.

**Spades** is the partnership game for four: partners sit across, everyone bids the tricks they'll take (or nil, none at all), spades are always trumps, and the first pair to 500 wins; take too many extra tricks and the bags cost you 100.

**Thirty-One** is for two to eight: three cards each, collect the highest total in one suit, knock when you're ahead, and the lowest hand loses one of three lives.

**Carpet Command** (working name) is a two-player toy-soldier battle with fog of war. It is the newest game, in an early first version.

**Gin Rummy** is for two: runs and sets are arranged for you, knock when your deadwood is 10 or less, and go gin for a bonus.

All five have computer players, so one person can fill a table.

<p>
<img src="images/32-hearts.png" width="49%" alt="Hearts with three computer players: Ada has led the 8 of clubs and Bram, out of clubs, has dumped the queen of spades on it; Sam's hand of spades and hearts at the bottom, and everyone's points">
<img src="images/33-poophead.png" width="49%" alt="Poophead with two computer players: their face-up cards on top of face-down ones, the empty deck and the pile with an ace on top, and Sam's face-up cards and hand of six">
</p>
<p>
<img src="images/34-spades.png" width="49%" alt="Spades with three computer players: Bram, Sam's partner, across the table and Ada and Cleo either side, each showing their bid; Sam's hand at the bottom and the bid buttons from Nil to 13 with 3 picked">
<img src="images/35-thirty-one.png" width="49%" alt="Thirty-One against two computer players: the deck and discard in the middle, each player's lives as dots, and the end of a round where Bram got 31 and everyone else lost a life, with all three hands shown">
</p>
<p>
<img src="images/36-gin-rummy.png" width="49%" alt="Gin Rummy against a computer player: Ada knocked with 8 deadwood and won the hand by 50; both hands are shown arranged into melds and deadwood, and Sam's new hand is below">
</p>

**Bingo** is 90-ball (or 75-ball) for up to eight, with the traditional calls ("Two little ducks, 22") every few seconds, read aloud if you like: mark your ticket as the numbers come, or turn on auto-mark, and win one line, two lines and the full house; anyone can pause for a cup of tea. **Chinese checkers** is the star-board race for two, three, four or six, alone or in teams: tap a marble to see every hole a step or a chain of hops reaches. **Roulette** (a single-zero wheel, with splits, streets and corners) and **Craps** (pass, don't pass, odds, come, place bets and the field) use play chips like Blackjack and Hold'em: everyone bets, presses Done, and the wheel spins or the dice roll. All four have computer players.

<p>
<img src="images/37-bingo.png" width="49%" alt="Bingo with two computer players: the last ball, 49, with its call, the board of the 59 numbers called so far, and Sam's ticket with the called numbers marked by auto-mark">
<img src="images/38-chinese-checkers.png" width="49%" alt="Chinese checkers for three: the star board turned so Sam's amber marbles are at the bottom, one picked with white dots where it can go, and the computer players' violet and teal marbles on the move, with the last hop shown as a dotted line">
</p>
<p>
<img src="images/39-roulette.png" width="49%" alt="Roulette with two computer players: the wheel after 36 red, the betting table with Sam's chips on 17, the second dozen and red, and everyone's chips, with the bots done betting">
<img src="images/40-craps.png" width="49%" alt="Craps: the dice showing 5 and 3, the point puck ON 5, and the pass line, don't pass, odds and field with Sam's chips on the pass line, odds and field">
</p>

**Bridge** is contract bridge for four in two pairs, scored Chicago-style over four deals. The auction explains every call in words as it's made ("2♥: hearts, eight tricks"), the bidding box offers only the calls that are allowed, dummy's hand goes face up after the opening lead and the declarer plays it, and a score sheet keeps each deal and shows the hands afterwards. Computer players can take any seat: they bid a simple natural system (the one the rules describe) and play by the usual rules of thumb, so one person can sit down with three bots.

<p><img src="images/45-bridge.png" width="70%" alt="Bridge with three computer players: East is playing 3NT with West's hand face up as dummy, the ace of clubs and four of clubs on the table, and Sam's hand as South at the bottom"></p>

**Letterworks** is a crossword tile game for two to four players, on our own board layout and tile set rather than the commercial game's. You build words from a private rack of seven tiles: tap a tile then a square (or drag it), and Playhall shows the words you're making and what they'd score before you commit. Every word is checked against ENABLE, a public-domain list of about 173,000 English words, and one that isn't allowed is turned down before anything is placed, so there are no challenges and no penalties. The Moves tab keeps the words played, and a panel lists all 96 two-letter words.

![Letterworks: Sam's first word, INERTIA, laid across the centre with all seven of his tiles for 54 points, his new rack beside the board, and the bonus squares](images/23-letterworks.png)

**Realm Duel** is a two-player creature card duel. Each player holds three creatures, each with its own strengths, an element and an ability. Every round both players secretly pick a creature and how it attacks (melee, ranged or magic), then both are revealed together: the quicker creature strikes first, elements beat one another in a cycle, and poison, stuns and shields carry over. The last player with creatures standing wins. The creature stats were balanced by simulating 20,000 games.

![Realm Duel against a computer player, round 3: the bot's Lumen Stag and two face-down cards with "Locked in" at the top, last round's fight (Sam's Stonehorn hit for 12, the Stag for 10) in the middle, and Sam's Stonehorn, Emberfox and Duskmaw with their stats and health, the Melee, Ranged and Magic buttons, and Lock in](images/25-realm-duel.png)

**Realm Battle** takes the same creatures to more players: two against two, three against three, or a free-for-all for three or four. Each round everyone also picks a target on the other side, and then every creature fights at once, fastest first; team mates see each other's picks, so they can gang up on one enemy. Bots can fill any seat.

<p><img src="images/46-realm-battle.png" width="70%" alt="Realm Battle, two against two: Sam (Amber, Sun team) choosing Stonehorn, melee, against Ada (bot); his team mate Bram has locked in Stonehorn against Cleo; the log of round 1 above"></p>

**Manor Mystery** is a murder at Blackthorn Hall for three to six players, with its own cast, objects and rooms. One suspect, object and room are sealed in an envelope. You move through the hall, suggest who did it, with what, in the room you're in, and the players after you must secretly show you one card that proves you wrong. Your notebook fills in what you've learned for certain and keeps your own marks. Accuse when you're sure: right wins, wrong puts you out, and if nobody solves it, nobody scores.

![Manor Mystery from Priya's seat at the start: the plan of Blackthorn Hall with three tokens in the Chapel and the hidden passages marked in the corners, Priya's six cards, the envelope, and her notebook with her own cards already crossed off](images/26-manor-mystery.png)

**Ship2Shore** is our own hidden-role game for five to eleven players, set aboard the merchant ship SS Marigold in 1943. Everyone secretly belongs to the Royal Navy, the enemy spies or the black market, and each side is steering for a different port: Plymouth, a U-boat rendezvous, or Lisbon. Each round a captain picks a watch, course orders are passed along in secret, and the ship moves on the chart; the crew can mutiny, inspect each other, or throw a suspect to the sharks, which is exactly how the black market's fixer hopes to win. Roles stay hidden from everyone, watchers included, until the end.

The chart is a diamond of hexagonal sea areas, from the start at the bottom to the three ports' waters along the top: the U-boats on the left, Lisbon in the middle and Plymouth on the right. Every course order is on one side's heading, and every sea area marks on its edges where each heading takes the ship from there. Usually that's towards that side's port, but some areas send a heading sideways or even back, so where the ship can go next changes as she sails. Those areas are tuned so that if every order were picked at random, the spies and the Navy would each win about 40% of games and the black market about 20%: the hardest win, with the sharks as its way out.

![Ship2Shore in round 6 with six players: the ship mid-chart with the three places she could sail next, the U-boat, Lisbon and Plymouth waters along the top, your secret role card (Royal Navy), Lee picking the bridge watch, and what only you know](images/28-ship2shore.png)

*Sam is Royal Navy. The ship's area shows its three heading marks larger, with a dotted line to where each order would take her. The players are shrunk to avatars and the chat to a rail, as they are in any game on a window this size.*

**Who Dat?** is a guess-the-face game for two, with our own cast of 24 drawn characters. Each player has a secret face. On your turn you ask a yes/no question about the other player's face, picked from the faces' features (a hat? glasses? red hair? green eyes?), and Playhall answers it from their secret face, so the answer is always right, then flips down the faces it rules out on your board. When you're sure, name the face: right and you win, wrong and you lose. Skin tone is never a question. Its computer player asks whichever question splits its faces still up closest to half.

![Who Dat? against a computer player: Sam's board with all but three faces flipped down (Abe, Oz and Vic), his own secret face (Abe), the questions with the ones already asked crossed out, and the questions both players have asked with their answers](images/31-who-dat.png)

*Sam against Ada (bot). After four questions each, Sam is down to Abe, Oz and Vic; Ada has two faces left.*

Three party games are our own. **Clue Words** is a team word game for four on a 5×5 board: one clue-giver on each side sees which words are theirs and gives one-word clues, and their partner guesses. The host can add their own words, or switch on picture cards, where every card is a drawing and the word is hidden. In **What Am I?** (3-8 players) everyone can see your word but you, and you ask yes/no questions until you can guess it; the decks are family words, with an opt-in grown-up deck (work, bills, commuting) and room for the host's own. **Fill the Blank** (3-8) has a judge read a question while everyone else plays an answer card face down; the judge picks the funniest, without knowing whose it was.

**Bounty Board** is chess with a Wild West shop (prototype art): each turn pays a little, captures pay by the piece taken, and dollars buy gadgets such as spurs, a lasso or an armoured vest, up to two per piece. Protect the Mayor; checkmate wins as in chess. **Pong** is the first real-time game: the server moves the ball ten times a second and players just hold up or down, so the people watching see the same rally live or on the room's delay.

Moves are animated so you can follow what happened: dice tumble, Snakes and Ladders tokens walk and climb or slide, Ludo tokens step and captured ones go home, checkers hop, Four in a Row discs bounce, Sea Battle missiles arc in and land with a flash or a splash, cards are dealt from a deck that riffles, chips slide to the pot and on to the winner, and Ship2Shore's orders fly in when they're passed to you. Each comes with a short **table sound** (dice, cards, chips, moves, shots, your turn, the move timer running low, the end of a game), made in the browser rather than played from files. They're kept quiet under voice chat and quieter still while someone is talking. A speaker button in the room mutes them or sets the volume, and they're off for people watching unless they turn them on.

Every game can be replayed move by move once it's over, from the first move with the controls always on screen, with cards kept hidden that weren't shown at the time, and the players can ask for a rematch that starts when they all agree.

Every game explains itself. The **Rules** tab in any room, and **How to play** when you pick a game in the lobby, give the goal in a sentence and then the essentials: taking turns, how the pieces move, how a game ends, and a few tips. Each new game has to come with its own.

![The Rules tab in a chess room: the goal, then taking turns, how the pieces move, special moves and how a game ends](images/12-rules.png)

---

## Any board game: the camera table

For everything nobody has written for Playhall, there's the camera table. The host types the game's name (Catan, say), points a camera at the real board on their own table and moves the pieces for everyone. A phone on a stand will do: the host shows a QR code, the phone opens it without signing in, and its rear camera fills everyone's stage, never cropped or mirrored. The link can only show a picture on that room's stage: no seat, no sound, no view of the room, and the host can cut it off at any time.

Playhall keeps the rest: the seats and whose turn it is, a dice roller (any mix of d4 to d20, rolled on the server and posted in the chat, so nobody argues about a roll), a score pad everyone can see, the move timer, voice and the chat. At the end the host enters the places, every player confirms, and only then does it count, on a leaderboard of its own for each game name.

![The camera table: whose turn it is with a Next turn button, a board on a wooden table filling the camera picture, the dice with Kai's roll of 12, the score pad, and the rolls in the table chat](images/27-camera-table.png)

---

## Computer players

When there aren't enough people for a game, the host can fill a free seat with a computer player: **Add a bot**, between games. Bots have names like "Ada (bot)", show as computer players in the room, and move on their own turn after a short pause so everyone can follow what they did. Every game has them except the camera table, which is a real board.

A bot plays from its own seat's view, exactly what a person sitting there would see, so it never knows anyone's hidden cards or roles. In Ship2Shore it steers for its own side's port, backs players it knows are on its side and votes against ones it knows aren't; Four in a Row and checkers look a few moves ahead; the chess bot looks two moves ahead and won't leave a piece hanging; the Letterworks bot searches the whole board for words its rack can make, checking every word it forms across; the Manor Mystery bot reasons from every card shown, even ones shown to someone else, and only accuses when it's certain; the Hold'em bot plays the odds of its own two cards; the Blackjack bot plays basic strategy. For chess, Letterworks, Manor Mystery, Four in a Row and checkers the host picks how strong a bot plays: gentle (for children), fair or strong. Games with a bot never count for the leaderboards.

![Four in a Row against a computer player: Sam has stacked three amber discs in the fourth column and Ada (bot) has blocked the top with a teal one](images/29-computer-players.png)

*Sam against Ada (bot). Sam's three in a row up the fourth column was blocked; Ada is building along the bottom right.*

New to a game? **Learn by playing** (under each game's How to play in the lobby) opens a private practice room with you already seated against gentle computer players. A coach in the corner says what to do now, in that game's own words ("Your turn. Tap a column to drop your disc…"), and steps through the rules one at a time; hide it once you've got the hang of it. The rules themselves have pictures for the games that need them, drawn with the games' own pieces: a winning diagonal, a checkers jump, the cards that score in Hearts, a Gin Rummy hand sorted into melds.

![A practice game of Four in a Row against Ada (gentle bot), with the coach in the corner: your turn, tap a column to drop your disc, and rule 1 of 9](images/47-learn.png)

**AI players** go a step further, in Ship2Shore, Texas Hold'em, Manor Mystery and the three party games (Clue Words, What Am I? and Fill the Blank). If the platform's admin points Playhall at a language model on their own server (it was built against a small model, Llama 3.1 8B, on the same machine), the host can add an AI player as well as a bot.

It makes the social moves itself (who to trust with the bridge, how to vote, who gets inspected or thrown to the sharks) and talks at the table, bluffing when that helps its side, while the computer player's rules make the moves that are pure arithmetic.

If the model is slow or answers something that can't be played, the rules play that move instead, so a game never waits. Nothing is sent anywhere except the admin's own server.

At Hold'em the model is told its cards, the board and roughly its chance of winning, then makes every bet and needles the table; in Manor Mystery it chooses what to suggest, which card to show when asked, and when to accuse, but only once it's certain.

Ask a bot or an AI player in the table chat what orders it had on the bridge ("Ada, what did you have?", or "helmsman, what were the orders?") and it answers, as a person would, truthfully or not: a bot on the spies' side that passed over a Navy order claims it never had one, and an AI player decides for itself whether to bluff.

![Ship2Shore in round 7 with two AI players and two bots: the ship mid-chart, Ada (AI) as captain picking the bridge watch, and the table chat with Ada and Bram talking about who to trust](images/30-ai-players.png)

*Sam (Royal Navy) with Ada (AI), Bram (AI), Cleo (bot) and Dov (bot). Ada has just inspected Bram and is picking the watch; in the chat Bram says he trusts Ada to get them to Plymouth.*

---

## A room that gets out of the way

The board always gets the space. Everything around it (the top bar, the players, the watchers, the chat) can be expanded, shrunk or hidden on its own, and three layouts set them all at once: **Default**, **Focus** for when you're playing, and **Social** for when the conversation matters more. Your choice is remembered for each game.

During a game, the players panel shrinks to avatars on its own (the game shows the players already) and opens again between games; on a laptop-sized window the chat shrinks to a rail of icons with unread counts until you open it.

Clocks and whose turn it is stay visible however small the panels get, and when the turn changes a banner in the middle of the board says whose it is, with "Your turn" large in the highlight colour over a briefly dimmed board (it shows in the browser tab's title too, so you notice when the tab is in the background). If you switch it on in Settings, a browser notification also tells you when your turn starts while the tab is hidden.

![The same room in the Focus layout: a thin top bar, players as avatars, the chat shrunk to a rail of icons, and the board filling the screen](images/06-focus.png)

On a phone the board takes the full width and everything else stacks beneath it. There's a light theme too, which follows your system unless you pick one.

Everyone has a **Settings** page. Ahead of voice and video, it's where you choose your microphone, speakers and camera if you have more than one of any, and check them before a game: a level meter that moves as you speak, a test sound through the speakers you picked, and a preview of your camera. Each computer or phone remembers its own choice. You can change your password there too, which signs you out on your other devices. Signing in has a **Keep me logged in** option, so a device you trust stays signed in.

Whoever runs Playhall gets a separate **platform settings** page, for things that apply to everyone: whether people can sign up or join as guests, whether voice, video and transcripts are allowed, the defaults for new rooms, the HTTPS certificate, other admins, and closing any room. A fresh install comes with an admin account whose password has to be changed at its first sign-in, before anything else opens.

Anyone in a room can **report** it, or a person in it, from the People tab: they pick a reason (rude, cheating, spam or something else) and can say what happened. Only admins see reports, and the person reported isn't told who reported them. Each report keeps the room's last 30 chat lines from that moment, so an admin can see what was said, then mark it dealt with and note what they did. A badge on the Platform link says how many reports are waiting, and an admin can suspend an account (straight from a report, or from the list of accounts) with a reason the player sees; it stops their sessions at once until the admin lifts it.

<p><img src="images/41-reports.png" width="70%" alt="The Reports card on the platform settings page: Kai reported Sam in the room Report check as rude or unkind, with Kai's words and the three chat lines before the report, a box for a note and a Mark as dealt with button"></p>

For younger players, an admin can put an account on a **progression ladder**. The admin orders the games into tiers (a suggested four-tier ladder, from Four in a Row and Snakes and Ladders up to Hold'em and Ship2Shore, is there to start from) and sets how many wins open each next tier. A player on the ladder can play and host only the games in their open tiers, can still watch any room, and climbs by winning, against people or computer players. Their lobby shows how many wins they need next, and the rest of the games stay locked until then: in a locked game's room they see a note instead of a seat to take. When a win opens a new tier, the room's chat says so.

<p><img src="images/42-ladder.png" width="40%" alt="A player's ladder in the lobby: 3 more wins in the open games to unlock tier 2, a progress bar at 0 of 3, tier 1 open with Four in a Row, Snakes and Ladders, Ludo, Colour Clash, Who Dat? and Bingo, and tiers 2 to 4 locked"></p>

<img src="images/24-settings.png" width="62%" alt="The Settings page: the microphone with its level meter, speakers with a Play a test sound button, the camera with a Preview button, and the table sounds: on or off, the volume, sounds while watching, and a test">

<p>
<img src="images/07-phone.png" width="300" alt="The room on a phone: the full-width board, the players, and the watchers' strip with the button to ask for a seat">
<img src="images/22-light-lobby.png" width="62%" alt="The lobby in the light theme">
</p>

---

## The host's rules

The host sets how the room works and can change most of it at any time: whether anyone may take a free seat or only people the host seats, the after-game rule, the time control (between games), a **move timer** for the games with turns (15 seconds to 5 minutes a move; run out and you lose, or in a game for more players your roll is made for you), a **delay for watchers** (off unless the host wants it: watchers then see the board and the players' chat up to two minutes late, so nobody can feed a player moves), whether watchers may write at the table, whether guests may play, whether the room shows in the lobby, and whether its games count for the leaderboard.

The host can also move a player to watching, remove someone from the room for good, hand the room to someone else, or close it.

If a player's connection drops mid-game, they have a minute to come back (everyone sees the countdown); after that, a two-player game goes to their opponent, and in bigger games play carries on without them.

Rooms tidy up after people too: someone who leaves between games gives up their seat after five minutes away, a host who has gone hands the room to someone still in it, and a room nobody has been in for an hour closes (its games and results stay).

![The Room rules dialog: seats, the after-game rule, the delay for watchers, the move timer, and the switches for who reads and writes what](images/08-room-rules.png)

A room can also have a **password**. The host and anyone already playing go straight in; everyone else is asked for it, and changing it means everyone else needs the new one.

<p><img src="images/09-private.png" width="480" alt="The prompt for a private room: this room is private, enter the room password"></p>

---

## Points, leaderboards and everyone's record

Every finished game is scored: **3 points for a win, 1 for a draw, 0 for a loss** (in games for three or more, second place will earn 1). The leaderboard ranks players for this week, this month and all time, separately for each game and for all games together, once they've played five games in the period. The game is picked from a searchable list that starts on All games and shows how many have played each. Only games between people with accounts, in rooms set to count, are scored; a game the host stopped doesn't count.

The top three stand on a podium, on gold, silver and bronze steps with a crown to match, and the leader gets a glow and a few sparkles. The table below puts the same crowns next to the top three (players who tie share one), shows each player's points as a bar against the leader's, and puts a flame next to anyone who has won three or more in a row.

![The all-time leaderboard for all games: Sam on the gold step in the middle with 120 points, Priya on silver with 116 and Alex on bronze with 94, each with a crown; below, the table with crowns next to the top three, a points bar in every row and everyone's last five results](images/10-leaderboard.png)

Each player has a page of their own: points, games played, points per game, win rate and their current streak; how they do as White and as Black; points week by week; how their games ended; their recent games; and their record against everyone they've played.

![Sam's stats: 120 points from 73 chess games, results as White and Black, points per week and how games ended, and head-to-head records](images/11-stats.png)

Finished games of chess, checkers and Four in a Row can be **replayed** move by move, from a player's recent games or from the card at the end of the game.

![A chess replay of Priya's four-move win: the final position, with buttons to go to the first move, back, next or last, and a slider showing move 7 of 7](images/21-replay.png)

### Tournaments

Anyone with an account can run a **tournament** for a two-player game: a knockout (the top seeds get byes, and a drawn game is played again), a round robin where everyone plays everyone, or Swiss, where each round pairs players on the same score who haven't met.

Players enter from the tournament's page, or from a link for an invite-only one. When the organiser starts it, Playhall seeds the players, opens a room for every game with both players already sitting down and the tournament's move timer, and puts a "Your game is ready" card in each player's lobby; Playhall also says so in the tab's title and, if the player allows it, with a browser notification.

Results come straight from the games, and they count on the ordinary leaderboards too. Anyone not in their room by the deadline loses by forfeit if the other player is there, and the organiser can settle a match by hand, withdraw a player, or give everyone more time. The tournament's page shows each round with a link to every game, and the table, with a tie-break for players level on points.

![A Four in a Row knockout: the semi-finals, one won 1-0 in a game and one settled by the organiser, the final between Lee and Priya with Watch and settle buttons, and who's still in](images/43-tournament.png)

A knockout is also drawn as a bracket, with the later rounds there from the start, and each player's stats page lists the tournaments they've played and where they finished.

![A six-player chess knockout drawn as a bracket: Kai and Ada through on byes, Priya and Sam winning their quarter-finals, Priya through to the final, Ada against Sam being played now, and the final waiting for the winners](images/44-bracket.png)

---

## Done, and still to do

Playhall is planned in five phases. Two are done, three are still to come, and a few smaller pieces can land alongside them.

### Done

- **Phase 1: the games.** Nine games on one shared kit of boards, pieces, cards, chips and dice: chess, checkers, Four in a Row, Snakes and Ladders, Ludo, Sea Battle, Blackjack, Colour Clash and Texas Hold'em.
- **Phase 2: voice and video, and any board game.** Voice, video and transcripts in every room, split between the players and the people watching the same way as the chat, and the camera table for real board games.
- **New games since then:** Letterworks, Realm Duel, Manor Mystery, Ship2Shore, Who Dat?, Hearts, Poophead, Spades, Thirty-One, Gin Rummy, Bingo, Chinese checkers, Roulette, Craps, Bridge, Realm Battle, the party games Clue Words, What Am I? and Fill the Blank, Bounty Board, Landgrab, and Pong, the first real-time game.
- **Every platform:** voice and video work in Chrome, Firefox and Safari, on desktop and phone (a family uses it daily on iPhones), and the server has instructions for Windows and macOS as well as Linux.
- **Since then, for every game:** animations and table sounds; computer players for every game (gentle, fair and strong in the strategic games and Paddle Duel), and AI players for Ship2Shore, Hold'em, Manor Mystery and the three party games; bigger tables (Hold'em for up to eight, Blackjack for up to seven); a room layout that gives the board more space during a game; and the leaderboard podium.

### Still to do

The three remaining phases, in order:

1. **Phase 3: OpenBOR rooms.** The server runs the open-source OpenBOR engine for beat-'em-ups and streams the game into the room, and up to four players control it from their browsers with a gamepad or keyboard. Playhall supplies neither the engine nor any games: an admin installs the engine from its official releases, and players import their own games.

   *Under way:* the server runs the engine on a virtual screen, sets all four players' controls, and streams its picture and its own sound (not the microphone) into the room's table, where players see it in place of a board. It's off unless the admin turns it on. In a test with four players, a button press showed up on screen in about a tenth of a second (0.12 s typically, never more than 0.16 s, measured on one machine with no network in between).

   Several rooms can run games at once without their sound mixing, and nothing is left running when a game stops.

   Still to come: playing a real game from start to finish, and stopping the game's first moment of sound from playing on the server's own speakers. A limited helper that gives each game room its own container is written and tested against a stand-in, but the container has not been built or run yet.

   <p><img src="images/48-openbor-room.png" width="70%" alt="The OpenBOR engine's own start menu streamed onto the table of a demo chess room, with no game loaded yet, and Priya (demo data) in the first seat"></p>

2. **Phase 4: share a game from your own PC.** A host runs any local-multiplayer game on their own computer; Playhall streams it to the room and friends play it remotely with their own controllers, which appear on the host's PC as ordinary game controllers.
3. **Phase 5: games from anyone.** A plug-in kit so other people's web games can run in a room, plus a faster, smoother version of sharing a game from your PC.

Alongside them, in no fixed order:

- **New kinds of game**
  - **Our own family and hidden-role games,** beyond takes on known ones. Three are designed on paper so far: Gull Point Keepers, a co-operative game of keepers saving ships in a storm; The Night Train, a hidden-role train robbery for five to ten; and Bank the Basket, a quick push-your-luck picnic game. Their rules are written up; none is built or play-tested yet.
  - **Realm Duel in full:** the 30-creature pool, a draft mode where players take turns picking creatures from a shared pool, and abilities that help a team mate in Realm Battle.
- **Playing with others**
  - **Tournaments, further:** tournaments for games of three or more.

---

## How it runs

Playhall is a Node.js server with a Postgres database, packaged as two containers for podman or Docker Compose, plus an optional third, the self-hosted LiveKit media server, for voice and video. People need only a browser. It serves HTTPS from the start: on first run it makes its own certificate (each device accepts it once), and a real certificate can be swapped in without a restart. It comes with demo data (eight players, six rooms and two months of games), which is what's in these screenshots.

## Status

Early: phases 1 and 2 of five are done, and Playhall runs on a home network, where a family plays it and reports what goes wrong; it isn't public yet.

CI runs on every push: over 600 unit tests of the game rules, the room logic and the scoring, including hundreds of random games (Hold'em checking no chips are ever created or lost, Realm Duel and Manor Mystery checking nobody sees hidden cards); an end-to-end test that plays games of chess and Letterworks over the real WebSocket and checks the results, stats and private rooms; a browser test in Chromium, Firefox and WebKit that plays on the real board on desktop and phone and checks the device settings with a fake microphone and camera; loading and removing the demo data; and building and starting the container image, then running the end-to-end test against it over HTTPS, and voice, video and the camera table between two browsers through the media server, in Chromium, Firefox and WebKit (Safari's engine).

A security review in November 2026 found nothing serious; its findings are fixed: no default admin password (a random one is printed once to the log), admin rights by name only for accounts that already exist, security headers on every response, and tighter proxying of the media server.

Source: [github.com/chrisnock-personal/playhall](https://github.com/chrisnock-personal/playhall)
