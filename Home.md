#PokeDex - by Anthony Torrero Collins#
This was originally an assignment I took on as part of the UDemy Swift Course provided by Mark Price, "[iOS 9 and Swift 2: From Beginner to Paid Professional](https://www.udemy.com/ios9-swift/learn/v4/overview)".

***
After spending way too much time putting doing the Pokedex assignment, I'm ready to put these screenshots on the showcase. I'll be putting the app on the App Store when I make a few final tweaks.

The app pulls from the v2 API. I used art by Jeshar Escoffery, http://s3ntrydesigns.wix.com, many thanks to him for being such a great artist!
![Launch Screen](https://github.com/antorcol/pokedex/blob/master/GitHub-Wiki-Graphics/PokeDex-Launch.png)
***
Home screen is Alpha list of CSV-retrieved Pokemon:
![Home Screen](https://github.com/antorcol/pokedex/blob/master/GitHub-Wiki-Graphics/PokeDex-Home-01.png)
***
Search with the top bar:
![Home Screen with Search](https://github.com/antorcol/pokedex/blob/master/GitHub-Wiki-Graphics/Pokedex-Seach.png)
***
I chose to put the stats and abilities on the same segment (there's a max of 3 abilities, and a known number of basic stats -- this was the easy panel).
![Stats Screen](https://github.com/antorcol/pokedex/blob/master/GitHub-Wiki-Graphics/PokeDex-Stats.png)
***
Moves were easier to get, but a bitch with the scroll view and collection scroller interacting.
![Moves Screen](https://github.com/antorcol/pokedex/blob/master/GitHub-Wiki-Graphics/PokeDex-Moves.png)
***
It was the sprites and evos that gave me the most trouble. Something about the alignments. If I had this to do again, I would have separate ViewController nibs to manage the different parts of the segments (right now I'm just hiding/revealing views).

Ancestors and Descendant Pokemon are clickable to navigate as well.
![Evolutions Screen](https://github.com/antorcol/pokedex/blob/master/GitHub-Wiki-Graphics/PokeDex-evos-01.png)
***
I found that with V2, there are multiple descendants. I handle that as well:
![Evolutions Screen](https://github.com/antorcol/pokedex/blob/master/GitHub-Wiki-Graphics/PokeDex-evos-02.png)
***
For speed, I did a number of time saving things. I pull the description early (on click from the main screen), and cache each Pokemon. When a Pokemon is cached, I change the background colors, and enable filtering on the cached.
![Cached on Home Screen](https://github.com/antorcol/pokedex/blob/master/GitHub-Wiki-Graphics/PokeDex-Cached.png)
![Cached Filtered](https://github.com/antorcol/pokedex/blob/master/GitHub-Wiki-Graphics/PokeDex-cache-filter.png)
***
As you can see from the previous image, I also enable favorites. You can mark a Pokemon as favorite without downloading it, and filter on your favs as well:
![Cached Filtered](https://github.com/antorcol/pokedex/blob/master/GitHub-Wiki-Graphics/PokeDex-favs-filter.png)
***
That's it. There's a couple of interesting things behind the scenes that I had to do to get things to work. I'll defer that until another time. Enjoy.

Check the README under the pokedex folder for some specific TODOs. The code also has commentary showing some of the want-to-haves.