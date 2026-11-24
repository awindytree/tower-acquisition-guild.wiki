# Playing the Game

## Getting started
**Windows:** download the repository, then double-click **`Play.bat`**. The first time, it sets things up (about a minute, and it needs internet). After that the game opens straight away.

You'll need **Python 3.10 or newer** from [python.org](https://www.python.org/downloads/). Tick "Add python.exe to PATH" when installing.

On any system, from a terminal:
```
python -m venv .venv
.venv\Scripts\activate        # Windows
source .venv/bin/activate     # macOS / Linux
pip install -r requirements.txt
python main.py
```

## The main keys
| Key | |
|---|---|
| Arrow keys / WASD / numpad | Move (four ways, no diagonals); walk into a creature to attack |
| `.` | Wait a turn |
| `g` | Pick up |
| `i` | Inventory |
| `e` | Equipment |
| `c` | Character sheet |
| `k` | Skills |
| `q` | Quest log |
| `x` | Look |
| `f` | Aim and shoot a bow or crossbow (and wind a crossbow) |
| `r` | Fish: cast a line (with a rod and bait) |
| `p` | The Angler's Log |
| `o` | Auto-explore |
| `t` | Travel to a place you know |
| `m` | The map |
| `l` | Message log |
| `z` | Ready your weapon's technique |
| `?` | Every key |

The README's [Controls](https://github.com/awindytree/tower-acquisition-guild#controls) section lists them all.

## Weapons and armour
**Eleven kinds of weapon:** dagger or knife, sword, haft, axe, whip, staff, bow, crossbow, claws or katara, gloves (or bare hands), and polearm. Each has its own skill that grows as you use it (the guild trainer takes you further), and the one you use most becomes your middle name. With practice, each kind learns a technique of its own, and you ready the strongest with `z`.

- **Whips and polearms have reach:** walk toward a creature two cells away in a straight line and you strike it before it reaches you.
- **Bows and crossbows** shoot with `f`. A crossbow needs winding after each shot. Up close, a bow lets you spring back out of a creature's reach, and a crossbow can slam it back with the stock.
- **Knives and claws** find the gaps in armour, and arrows are made to pierce it.

**Armour goes by slot:** head, chest and legs, plus the windcatcher. A piece is just what it is; there are no armour classes. What makes it strong is its tier.

**Every weapon and armour piece has a tier,** shown after its name: an "arming sword +4". Each tier makes it a little better, and there's no ceiling. The **smith** raises a piece with materials and a fee, paid only if it works. The higher you go, the more it costs and the likelier it is to fail, and far enough up a failure can ruin the piece altogether. At home you can raise a piece a few tiers yourself, with materials alone.

**Every fifth tier, a piece takes on a trait,** something it does that no other piece quite does: a blade that makes things bleed, a helm that keeps you clear-headed, boots that walk unhurt through ash. A piece never gets the same trait twice, and its traits work while you wear or wield it.

**Materials** come from what you hunt, in five families (hide, bone, chitin, metal, fibre), each in a common, an uncommon and a rare kind. The rarer kinds come from tougher creatures. A sixth family, **scale**, comes from fish (see Fishing). Each weapon and armour piece is made from two families, and its higher tiers call for the rarer kinds. A **materials pouch** from the supplier carries them without filling your pack.

## A home of your own
A Hunter can buy a place of their own, one at a time:
- **A house in Bytorsskug**, the dearest, a few streets from the guild hall and the Wayfinder.
- **A house in Ingenfjel**, out in the village by the stables and the great boga circuit.
- **A stead along the Towerway**, the cheapest, a short walk west of the city.

A home starts bare. Over time you can add a **bed** (sleep there to heal and mend minor injuries), a **chest** of your own, and **trophy shelves** for any trophy you want to keep.

A home can also be a small workshop:
- **The Bytorsskug house** takes a **forge**, for raising weapons and armour, and a **workbench**, for repairing Common artifacts yourself.
- **The Ingenfjel house** has room for one workbench, which does both jobs.
- **The stead** has room for neither. Hope you're friends with the smith.

Repairing an artifact at home costs no shards but takes a Pulse, and you need to know what the artifact is first. Your home belongs to the city, like the guild stash: when one Hunter is gone, the next moves in.

## Fishing
Fishing is common on the Overland, and the **Watermen and Anglers' Guild** looks after those who live by it. Its **tackleman** sells tackle and bait, buys fish, and trains **Angling**.

**Where.** The city river, and the Brisering's river, lakes and ponds. Each lake is its own water with its own fish, and some fish live only on one side of Myligast, only in some lakes, only on certain Pulses, or only in the holidays between the Duels. Many feed only in the light or only in the dark, so the same lake holds different fish in the Light Duel and the Dark. What you keep is gone from that water until it recovers, and a water fished hard bites slowly.

**How.**
- **Cast** with `r`, at water within your rod's reach. A longer cast lands in deeper water.
- **Wait** for a bite (`.`) and **strike** (Enter) when the float goes under: a turn or two, no more.
- **Fight it.** Each turn, reel it in, hold it, give it line, or steer it away from snags. Too much strain snaps the line; too little and the hook falls out. With practice in **Angling** you learn to read what a fish is about to do.
- **Landed:** keep it, let it go, or gut it there.

**Tackle** has slots of its own in the equipment window: **rod**, **reel**, **line**, **hook**, and a **float or sinker**. Only a rod is needed to start. A heavier line holds bigger fish but wary ones see it; a hook should suit the fish's mouth; a float gives you longer to strike, and without a sinker your bait never reaches deep water. Tackle has tiers and traits like any gear, and the tackleman raises it. A **tackle box** carries your baits and lures without filling your pack.

**The miasma's waters** can be fished too, but they are their own thing. The fish there are wrong, the creatures nearby hear a splash, and some catches pull back hard enough to drag a Hunter into the water. A gutted miasma fish may hold something it swallowed: shards, a broken Tower Artifact, or a bottle with a scrap of writing in it.

**What a catch is for.**
- **Sell it** by weight to the tackleman, or to the Guild's **fishmonger**, who pays better.
- **Gut it** (as you land it, or `u` on one in your pack) for fillets, scales, eel skin, bone, and now and then a pearlstone. Scales, skin and pearlstone are the **scale** family of materials, worked into line and floats. Nobody eats miasma fish.
- **Cook it** at a Brisering camp: grilled fish, fish stew, fish broth.
- **Hand it in** for a "fresh catch wanted" request on the notice board.

**Collections.** The **Angler's Log** (`p`) keeps every kind you've hooked, caught, and come to know. Land every kind a water holds and the Guild rewards you. The tackleman keeps the Guild's **record book**, and a new heaviest pays. A few waters hold a fish the anglers know **by name**; each can be caught only once, ever. A home can have a **fish tank**.

**Contests.** The Guild holds a fishing contest in the holidays after each Duel, and a smaller weigh-in through the first Cycle of each Reckon: one kind of fish at one water, heaviest wins, against the Guild's anglers and your fellow Hunters. The Guild's angler on the riverbank by the tackle shop keeps the book.

**A living.** A Hunter's middle name follows their living: when more than half of your last 1,000 shards came from fishing, you're an **Angler**; when they came from hunting, it's the weapon you use most.

## Out in the miasma
**Named creatures.** Now and then you'll meet a creature the Guild knows by name: "Idred the Venomous", or with a second mark, "Armoured Idred the Venomous". The Guild names them from Hunters' reports, and the marks mean what they say. They're worth more experience, and their bodies have their own place on the trophy wall.

**Faints.** A hunt starts with no faint in hand. Each new area you reach marks the way back and earns one, up to your limit. Fall without one, and that Hunter's story is over.

**Maps.** The same words always lead to the same place, so the Guild can keep maps. Scout a place properly (go into every area and see at least half of it all told), then report it to the clerk with your field notes. Once the Guild has built its **Cartographer's Study**, the cartographer at his window off the front hall draws maps from those reports and sells them for around a hundred shards. A map shows the whole place every time you go there. The Guild's reports outlast you; your maps don't.

**Recovery contracts.** When a Hunter doesn't come back, their pack is still out there. The Guild posts contracts to bring it home: packs of your own fallen Hunters, of Hunters of the hall, and of Hunters you never met. Bring a pack home and its owner is remembered in the Hall of Hunters. Not everything survives out there: the shards do (and the Guild takes its dues on them), about half the materials, and each weapon, armour piece and artifact about half the time. Nothing else makes it. What does goes into the guild stash for whoever comes after.

## The shape of a career
1. In **Bytorsskug**, talk to the guild clerk, take a contract or bounty, and stock up.
2. Walk into **the Wayfinder** in the plaza and choose your three words.
3. Find your way through the areas to what you came for, then back to the **trail home** (or use a rope). It brings you out at the edge of the Brisering, on the side that matches the place's land: the Wayfinder can't bring you back.
4. **Walk home** to Bytorsskug (travel-to, `t`, takes you to a gate). The roads are quicker than open country, but they're watched: highwaymen keep tolls, deserters and Hunters gone bad wait for anyone coming in rich from the edge, and hungry people ask for what you can spare. Pay, talk, bluff, run, go round, or fight. Bleeding and poison keep working on the road, and Hunters have died out there. Along the way: camps every 20 km (cook what you forage, sleep by the fire, hear the travellers' news), berry thickets, herb patches and mushroom rings to gather from, and the Towerway's caravans, who trade, let you walk in their company, and pay for a guard.
5. **Report to the guild clerk:** a contract isn't done until the clerk hears it.
6. In the city: take broken artifacts to the **Artificer**, report your field notes, have the **smith** work on your gear, and pay your **dues**.
7. **Rest.** Every hunt leaves you owing rest, about a Reckon. Each Pulse that passes pays some of it, and a bed pays faster: the Guild's bunks, then a home of your own (the stead, Ingenfjel, then the Bytorsskug house). With no bed, anyone can sleep in the straw of the **boga stables** by the Towerway gate, though straw only gets you so rested. The Wayfinder won't take you through while you owe a Reckon or more; owing less, you can set out weary: the more you owe, the worse it goes.
8. Grow your skills, sit for rank, and go further. When a Hunter falls or retires, the next one carries on in the same city.
