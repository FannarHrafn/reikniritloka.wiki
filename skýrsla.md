in the game league of legends all players have 6 inventory slots and can buy items from a shop with gold they earn during gameplay to equip their champions with, some of those items raise your champions health, armor and magic resist.

i want to make a program capable of calculating which items to buy for the most effective health based on how much gold you have to spend at the shop and how much health you already have, maybe even calculate both most effective purchases to negate attacks and most effective purchases to negate magic.

to get an idea of gold efficiency i start by taking the cheapest option for each stat that you can buy for example:

Ruby crystal: 150 health for 400 gold
this is the cheapest option in the shop for health and it has a gold efficiency of 2,66... gold per point of health

Null-magic mantle: 25 magic resist for 450 gold
the cheapest option for magic resist is already way more inefficient as you pay 18 gold per point of magic resist

gold efficiency being calculated as _eff = (stats/item price) * 100_ multiplied by 100 as usually this is a percentage but we want gold spent per point of stat bought