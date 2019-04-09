in the game league of legends all players have 6 inventory slots and can buy items from a shop with gold they earn during gameplay to equip their champions with, some of those items raise your champions health, armor and magic resist.

i want to make a program capable of calculating which items to buy for the most effective health based on how much gold you have to spend at the shop and how much health you already have, maybe even calculate both most effective purchases to negate attacks and most effective purchases to negate magic.

to get an idea of gold efficiency i start by taking the cheapest option for each stat that you can buy for example:

![](https://vignette.wikia.nocookie.net/leagueoflegends/images/8/82/Ruby_Crystal_item.png/revision/latest?cb=20171221231159)

Ruby crystal: 150 health for 400 gold
this is the cheapest option in the shop for health and it has a gold efficiency of 2,66... gold per point of health

![](https://vignette.wikia.nocookie.net/leagueoflegends/images/2/2a/Null-Magic_Mantle_item.png/revision/latest?cb=20171221224914)

Null-magic mantle: 25 magic resist for 450 gold
the cheapest option for magic resist is already way more inefficient as you pay 18 gold per point of magic resist

![](https://vignette.wikia.nocookie.net/leagueoflegends/images/6/6f/Cloth_Armor_item.png/revision/latest?cb=20171221061326)

Cloth armor: 15 armor for 300 gold
armor usually costs less than magic resist due to attack damage being more prevalent in the game than ability damage and thus armor needs to be more readily available than magic resist, 20 gold per point of armor

Items bought in league work in the way that you first buy basic components like the ones above and then upgrade and/or combine them until you get a completed item that offers something unique for example:

![](https://github.com/FannarHrafn/reikniritloka/blob/master/images%20for%20wiki/adaptive%20helm.PNG)

Its build path or "Recipe" is shown below, numbers in parenthesis is the gold spent to combine the lesser items, numbers not paranthesis is how much gold spent total to own that item

![](https://github.com/FannarHrafn/reikniritloka/blob/master/images%20for%20wiki/adaptive%20recipe.PNG)

above you see that the recipe combines a Ruby crystal and null-magic mantle into a Spectre's cowl shown below:

![](https://github.com/FannarHrafn/reikniritloka/blob/master/images%20for%20wiki/spectres%20cowl.PNG)

gold efficiency being calculated as _eff = item price/stats on item_ this gives us how much gold per point of stat bought costs us