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
| War-leaders follow you / spread out | G | Follow me button |
| Diplomacy | K | Menu, then Diplomacy |
| Your warband | B | Menu, then Warband |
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
| Warband | Hire militia, hire a seasoned warrior (towns and kingdom seats, three times the price), or hold a feast that heals your followers and makes them hit harder for 90 seconds |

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

## Soldier ranks

Every follower is a named soldier who earns experience and rises through five ranks. Each rank has better arms (you can see them on the soldier), more health and harder blows:

| Rank | Experience | Arms |
|---|---|---|
| Militia | 0 | Knife or hand axe, plain shield, leather cap |
| Spearman | 30 | Ash spear, rimmed shield |
| Warrior | 80 | Sword, iron helm, leather jerkin |
| Veteran | 160 | Sword, mail byrnie, iron-bossed shield |
| Huscarl | 280 | Dane axe, mail, the best shield |

### Archers

Archers have their own line of five ranks. They hang back and shoot arrows from range. If an enemy closes in they step away, and if they're caught they draw a knife (a weak blow).

| Rank | Experience | Reach | Arms |
|---|---|---|---|
| Hunter | 0 | 16 paces | Hunting bow, hood |
| Archer | 30 | 18 paces | Stronger bow, full quiver |
| Bowman | 80 | 20 paces | War bow, leather jerkin |
| Marksman | 160 | 22 paces | Iron helm, faster shots |
| Master Archer | 280 | 24 paces | Mail, the finest bow |

- Each rank shoots faster and hits harder, and has more health, though less than foot soldiers of the same rank.
- They earn experience and savings the same way as foot soldiers, and promotions cost the same.
- **Hiring at a market:**
  - **Hire a hunter:** the same price as militia.
  - **Hire a seasoned bowman:** towns and kingdom seats only, three times the price. Starts at Bowman.
- **Enemy archers:** some enemy soldiers are archers too, about a third of town and kingdom garrisons and some of every war band. Their arrows can hit you, so close in fast or let your shield wall take the brunt.

**Paying for promotions:** experience makes a soldier *ready* for the next rank, but the new arms must be bought first:

| Foot rank | Archer rank | Cost of arms |
|---|---|---|
| Spearman | Archer | 15 silver |
| Warrior | Bowman | 35 silver |
| Veteran | Marksman | 70 silver |
| Huscarl | Master Archer | 120 silver |

- **Soldiers' own savings:** each soldier keeps a purse that grows from:
  - 1 silver of wages at every tribute
  - 2 for each kill
  - 2 for each battle won
  - 4 as their share of plunder when you take a settlement

  Once a ready soldier has saved enough, they buy their own arms and rise in rank by themselves.
- **Paying it yourself:** to promote someone sooner, open the warband screen (**B**, or **Menu**, then **Warband**) and pay whatever their savings don't cover.
- **Ready count:** the info panel shows how many soldiers are ready to rank up.

**Experience:**
- **10** for each kill the soldier makes.
- **5 to 20** for every soldier who fought in a battle you win. Bigger battles give more.
- **10** for every follower when you take a settlement.

**Joining and losing soldiers:**
- New followers from captures, and the ones you start with, join as militia.
- At a town or kingdom market you can hire a seasoned soldier who starts at Warrior.
- A fallen follower is lost for good, so keep your veterans alive.
- If you can't pay wages, the lowest ranks leave first.
- Press **B** (or open the **Menu** and tap **Warband**) to see each follower's rank, kills, health and progress to the next rank.

**Other peoples' soldiers have ranks too:**
- Village garrisons are mostly militia and spearmen.
- Towns hold spearmen and warriors.
- Kingdom seats hold warriors and veterans.
- War bands and patrols are mostly spearmen and warriors.
- Outlaws are militia.

## Renown

Renown is your standing among your people. It decides how many followers you can lead, how many settlements you can hold and how many allied war-leaders (your companions) ride with you. You gain it by:

- cutting down foes (+1 each, +6 for an enemy war-leader)
- winning battles (+2, plus up to +6 for kills)
- taking settlements (+10 for a village, +20 for a town, +35 for a kingdom seat)
- driving off raids (+10) and escorting merchants (+6)

| Title | Renown | Followers | Settlements | Companions |
|---|---|---|---|---|
| Freeman | 0 | 4 | 5 | 1 |
| Champion | 40 | 6 | 7 | 1 |
| Thegn (Vikings: Hersir) | 120 | 8 | 10 | 2 |
| Ealdorman (Vikings: Jarl) | 250 | 10 | 15 | 2 |
| King | 450 | 12 | 22 | 3 |
| High King | 700 | 16 | all | 3 |

Your title and progress show under your health bar and at the top of the warband screen (B). You can't take a settlement while you're at your limit: win more renown first. Companions only join up to the number you picked at the start, and the others wait until your renown is high enough. Your allied war-leaders also stop conquering while you're at your limit. Saves from before renown start with a title that matches what they already hold.

## Sellswords

Pick **Sellswords** at the start to belong to no people. You start at Tamworth with 60 silver, 2 followers and peace with everyone. Markets of any people you're not at war with are open to you.

- **Contracts:** open Diplomacy (K) and choose *Sell your sword* for any people at war. They pay up front (25 silver, plus 15 per renown title, plus 10 for the Angles, Saxons or Vikings). For 5 minutes you're their ally and at war with one enemy of theirs, the one pressing hardest on their borders.
- **Pay:** 3 silver bounty for every kill of that enemy. When you take one of their settlements you choose: hand it to your paymaster for double its plunder as a bounty, or keep it for yourself and anger them.
- **Envoys:** while you're free, peoples at war send envoys offering contracts.
- **When the contract ends:** you're back at peace with their enemy, unless that enemy hates you enough to hold a grudge. Breaking a contract early angers your paymaster and makes every people trust you less.
- **Land of your own:** sellswords can hold land under the Sellswords banner, within the limit set by your renown. Take it while under contract, or declare war on a people yourself (K) and take theirs. Your land pays tribute, and rival war bands may raid it.
- **Companions:** a sellsword has none until they swear to a people.
- **Swearing yourself to a people:** finish a contract for a people and win their friendship (mood Friendly), and you can swear yourself to them from Diplomacy. Their settlements become yours, the land you won yourself flies their banner, you take on their wars and friendships, their war-leaders become your companions, and your new lord raises your title so you can hold their land. You can swear to the Angles, Saxons or Vikings (and gain their perk) or to any kingdom: Northumbria, Mercia, Kent, the Britons or the Gaels.

Sellswords are offline only.

## Diplomacy

Press **K** (or open the **Menu** and tap **Diplomacy**) to deal with every other people: the two rival peoples and the kingdoms of Northumbria, Mercia, Kent, the Britons and the Gaels. Everyone starts at war with you.

- **War:** their warriors fight you and your men, and you can take their land.
- **Peace:**
  - Neither side fights or raids the other.
  - You can't take their settlements while the peace holds. Walk into one and you're told to declare war first.
- **Alliance:**
  - Their warriors fight your enemies when they're nearby.
  - Their markets open to you.
  - Their war-leaders, if they have any, won't raid you.

**Making a deal:**

- **Offer peace:** send an envoy. You can make the offer sweeter with 50 silver. If they refuse, they won't hear another envoy for a minute.
- **Propose alliance:** possible once a peace has held for two minutes and they like you enough.
- **Gift 25 silver:** improves their mood.
- **Declare war:** you can break a treaty at any time. Breaking a young peace or an alliance makes every people trust you less.

**Mood:** each people's mood runs from Hateful to Warm. The panel tells you whether an offer is likely to work.
- These make it worse:
  - taking their land
  - killing their warriors
  - your infamy
- They're more willing to make peace when you're stronger than them or have just taken one of their settlements.
- The rival peoples are harder to win over than the kingdoms.

**They act too:**
- A people losing to you may send an envoy asking for peace, sometimes with tribute in silver.
- A friendly people at peace may propose an alliance.
- A people that comes to hate you may declare war.
- An ally whose mood sours ends the alliance.
- Robbing a caravan of a people you're at peace with means war.

**Between the other peoples:** the other peoples keep their own treaties with each other too.
- At the start, the rival peoples are at war with everyone. The kingdoms are mostly at peace with each other, apart from a couple of feuds.
- As the game goes on, they act on their own:
  - Neighbours declare war, especially on someone weaker.
  - Long wars end in peace, especially when one side is losing badly.
  - Peoples who share an enemy may swear an alliance, and alliances can lapse.
- When a war breaks out, the victim's allies may join it.
- **What their treaties change:**
  - Peoples at war send war bands against each other's land. This includes the kingdoms, not only the rival peoples.
  - Their warriors fight when they meet.
  - Peoples at peace or allied leave each other alone, and war-leaders won't attack their friends' land.
- **How it affects you:**
  - Declaring war on a people may bring its allies into the war against you.
  - Allying with someone's enemy sours that people's mood toward you.
  - Sharing an enemy warms it, and makes an alliance easier.
- Each row of the diplomacy panel lists who that people is at war and allied with, and a news list shows the latest treaties and wars. Big changes also pop up as messages.

Diplomacy is for single-player games. Online, everyone is at war.

## War-leaders

Other war-leaders roam the island alongside you: Angle and Saxon thegns and Viking jarls, each with better gear and their own warband. When you start a saga you can choose:

- **0 to 3 war-leaders** on your side.
- **0 to 2 rival war-leaders** for each of the other two peoples.

You can change these from the pause menu at any time; doing so replaces every war-leader with fresh ones.

**What war-leaders do:**

- They pick targets, march along the roads (or sail to islands) and take settlements. They work the same way whether you're nearby or far away.
- After a capture they rest and recruit more men. When they fall, they return after about 20–30 seconds.
- **Your war-leaders:**
  - Their captures count for your people, so their tribute comes to you.
  - They race to defend your land when it's raided.
  - Sometimes they come to help when they see you fighting.
  - Press **G** (or tap **Follow me**) to have them follow you; press again (**Spread out**) to let them act on their own.
- **Rivals:**
  - They take neutral land and raid yours. A warning names the war-leader leading the raid.
  - They fight anyone in their way, including you.
- **Name tags and minimap:** every war-leader has a name tag and a health bar above their head, and a lettered dot on the minimap. Your war-leaders' dots have a white outline.

**Scoreboard:** every village, town and hall has a **notice board** beside its market. Walk up to it and press **E** (or tap **Read**) to see each people's land, and every player's and war-leader's captures, kills, deaths, warband size and what they're doing right now. Walk away to close it. On a computer you can also hold **Tab** anywhere.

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
  - everyone's score on the scoreboard
- **The host:**
  - The first player on a server hosts the world. Their map is the shared one, and the war-leaders run on their game.
  - If the host leaves, the next player takes over without interruption.
- **Saves:** your character (silver, gear, pack) and the world you last saw are saved separately for each server.

**Limits:**

- **Who can join:** online play works only when the game is opened on claude.ai by signed-in people who have access to it. The owner shares it with them from the Share menu. People opening a public link, or the downloaded HTML file, play offline.
- **What isn't shared:** each player's own followers, garrisons, merchants and villagers are simulated on their own screen.
- **Nothing is stored online:** a server's world lasts while someone is on it. When the first player comes back, their saved copy becomes the world again.
