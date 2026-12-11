# Longship Saga

An open-world, third-person conquest game set on a low-poly island shaped like early medieval Britain. Play as an Angle, a Saxon or a Viking. Fight the garrisons of villages, towns and kingdom halls, then hold the ground to raise your banner. Meanwhile, rival peoples raid your lands.

It's a single HTML file. Open `index.html` in a browser to play. It loads three.js r128 from cdnjs, so it needs an internet connection.

## Controls

| Action | Keyboard and mouse | Touch |
| --- | --- | --- |
| Move | W A S D or arrow keys | Left thumb pad |
| Look | Drag, Q / E, wheel to zoom | Drag anywhere |
| Strike | Click or F | Strike button |
| Run | Shift | Run button |
| Jump | Space | |
| Map | M or click the minimap | Tap the minimap |
| Trade at a market | E | Trade button |
| Talk to a villager | T | Talk button |
| Teammates follow you / spread out | G | Follow me button |
| Chat | Enter | Chat button |
| Scoreboard | E at a notice board, or hold Tab anywhere | Read button at a notice board |
| Eat or drink | 1–5 | Tap the pack bar |
| Menu | Esc | Menu button |

Walk into the sea to sail a longship.

## The peoples

- **Angles** start at Rendlesham. *Kin-band:* you start with 3 sworn followers and gain 2 with every capture.
- **Saxons** start at Wintanceaster. *Shield wall:* you take 35% less damage.
- **Vikings** start at Orkneyjar. *Longships:* you sail twice as fast and strike 25% harder.

## How it plays

- There are 33 settlements: villages, towns with palisades, and kingdom seats with great halls.
- The main island is surrounded by smaller islands: Orkneyjar and Sudreyjar in the north, Hjaltland beyond them, Manaw in the west sea, Wiht off the south coast, Fresenholm off the east coast, and the green isle of the Gaels (Dun Glas and Ros Ard) far to the west. Sail to reach them.
- Defeat a settlement's garrison, then stand inside it to capture it.
- Every capture adds warriors to your warband, and they follow you and fight beside you.
- Dirt roads link neighbouring settlements, and patrols walk them:
  - Your own patrols guard your lands and attack any enemy they meet. More of them patrol as your realm grows.
  - Rival peoples and neutral kingdoms patrol their own lands, and they're hostile when you cross paths.
- Rival war bands march along the roads to raid your settlements. Vikings, and any people with no road to the target, land by longship instead.
  - War bands show on the minimap as triangles in their people's colour. A band heading for you gets a dashed line to its target.
  - Cut a war band off on the way, or meet it at the walls. If it arrives, it raids: drive the raiders off within 75 seconds or lose the settlement.
- Rival war bands also march on neutral settlements and take them if they arrive in strength.
- Hold every banner on the islands to become High King.
- Progress saves to your browser's local storage.

## Silver and markets

**Earning silver**

- Tribute arrives every 45 seconds: villages pay 4, towns 10 and kingdoms 20.
- Loot drops from every enemy that falls.
- Capturing a settlement brings plunder: 15 silver for a village, 35 for a town and 70 for a kingdom.

**Costs**

- Each follower takes 1 silver in wages at every tribute. Followers you can't pay leave.
- If you fall in battle, looters take a quarter of your purse.

**Markets**

Every settlement you hold has a market stall. Stand at it and press E. Villages sell the basics, towns sell more, and kingdom seats sell everything.

| Goods | What's for sale |
| --- | --- |
| Weapons | Ash spear (longer reach), bearded axe, pattern-welded sword, Dane axe |
| Shields | Rawhide-rimmed, iron-bossed and painted linden. Each blocks a share of the damage you take |
| Armour | Leather jerkin, iron helm and mail byrnie, each adding health |
| Food | Rye bread, smoked herring and roast boar, to restore health |
| Drink | Ale (Courage: hit 20% harder) and mead (Battle-fury: hit 40% harder) |
| Warband | Hire warriors, or hold a feast that heals your followers and makes them hit harder for 90 seconds |

Weapons and armour show on your warrior. Food and drink go in your pack, which holds up to 9 of each. Use them with keys 1–5.

## Merchants

Merchant caravans travel the roads between settlements: a merchant, a laden pack mule, and sometimes a guard or two. Walk near one to see who they are, what they carry and where they're going.

- **Escort:** stay close for at least half the journey and the merchant pays you on arrival. Outlaws sometimes ambush caravans on the road, and beating them earns a 20-silver bonus. A successful escort also lowers your infamy.
- **Trade tolls:** any merchant that reaches a settlement you hold pays an 8-silver toll.
- **Rob:**
  - Strike a merchant or their guards when no enemy is in reach. The guards fight and the merchant runs.
  - Cut the merchant down before they get 70 units away and you take their silver, plus some goods: wine becomes mead, salt becomes herring, honey becomes ale, and grain becomes bread.
- **Infamy:**
  - Each robbery adds 1 infamy, up to 5, and every market charges 10% more per point.
  - Infamy fades by 1 every three tributes.
- You can't rob your own people's merchants.

## Villagers

Every settlement has tilled fields outside its walls, and coastal settlements have a fishing spot on the shore. Villagers work them:

- **Farmers** in straw hats hoe the rows of barley, wheat and beans, and now and then carry the harvest home. They grow bread, and some brew ale.
- **Fishers** cast their lines from the shore and catch herring.
- Villagers run from nearby fighting. They are never harmed, even by a stray swing.

Walk up to a villager and press **T** (or tap **Talk**) to speak with them:

- **What news?** War bands on the move, raids happening now, merchants on the road (and which way they went), which people is growing strongest, where to buy mail, and how many warriors guard their own settlement.
- **Which lands are weak?** The worst-guarded settlement nearby, with its distance and direction, plus the nearest kingdom seat. In enemy lands, villagers make good scouts.
- **Buy their produce:**
  - It is cheaper than the market, and 20% cheaper again in your own lands.
  - Infamy raises the price.
  - Stock is limited and refills as they work.
- Their greeting depends on whose land you're in and on your infamy.

## Other players (AI)

The island feels like a multiplayer server: AI players join alongside you, each with a player-style name, better gear and their own warband. When you start a saga you can choose:

- **0 to 3 AI teammates** on your side.
- **0 to 2 AI rival players** for each of the other two peoples.

You can change these from the pause menu at any time; doing so replaces everyone with fresh players.

**What AI players do:**

- They pick targets, march along the roads (or sail to islands) and take settlements. They work the same way whether you're nearby or far away.
- After a capture they rest and recruit more men. When they die, they respawn after about 20–30 seconds.
- **Teammates:**
  - Their captures count for your people, so their tribute comes to you.
  - They race to defend your land when it's raided.
  - Sometimes they come to help when they see you fighting.
- **Rivals:**
  - They take neutral land and raid yours. A warning names the rival player leading the raid.
  - They fight anyone in their way, including you.
- **Name tags and minimap:** every AI player has a name tag and a health bar above their head, and a lettered dot on the minimap. Teammates' dots have a white outline.

**Chat:**

- AI players chat as they go:
  - calling out targets
  - bragging about captures
  - complaining when they die
  - taunting the other side
- Press **Enter** (or tap **Chat**) to talk to them. Teammates understand simple orders:
  - "follow me" or "help": they come to you.
  - "take Hereford" or "defend Lunden": they go there. Any settlement name works.
  - "spread out" or "go take stuff": they act on their own again.
  - Put a teammate's name in the message to order only that player.
- Rivals may answer trash talk.

**Scoreboard:** every village, town and hall has a **notice board** beside its market. Walk up to it and press **E** (or tap **Read**) to see each people's land, and every player's captures, kills, deaths, warband size and what they're doing right now. Walk away to close it. On a computer you can also hold **Tab** anywhere.

## Online with friends

Several people can play in the same world at once.

**Joining:**

1. On the "Choose your people" screen, pick **Online with friends**, type your name and a server name, then pick your people.
2. Everyone who joins the same server name shares one world. The screen lists servers that have players on them right now.

**How it plays:**

- **Teams and fighting:** players of the same people are a team. Players of different peoples can fight each other.
- **What everyone sees:**
  - every player, with a name tag and health bar
  - other players' attacks, which also hurt the enemies around them
  - captures, which change the map for everyone
  - chat
  - everyone's score on the scoreboard
- **The host:**
  - The first player on a server hosts the world. Their map is the shared one, and AI players run on their game.
  - If the host leaves, the next player takes over without interruption.
- **Saves:** your character (silver, gear, pack) and the world you last saw are saved separately for each server.

**Limits:**

- **Who can join:** online play works only when the game is opened on claude.ai by signed-in people who have access to it. The owner shares it with them from the Share menu. People opening a public link, or the downloaded HTML file, play offline.
- **What isn't shared:** each player's own followers, garrisons, merchants and villagers are simulated on their own screen.
- **Nothing is stored online:** a server's world lasts while someone is on it. When the first player comes back, their saved copy becomes the world again.
