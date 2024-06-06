Some context for the app.

JASM started out as 'GIMI ModManager' this is still used as the root namespace for the code. It started out in the middle of the summer 2023 when I wanted to find an open-source C# GUI project to contribute to and work on. I'd recently gotten into Genshin modding and thought maybe there were some open-source projects I could help with, but I couldn't find any that seemed interesting to work on. So, I decided to try and make my own. I'd created an app with the UNO platform before, so I decided to try out the new bleeding edge UI framework from Microsoft, WINUI 3 :)

The first versions of GIMI_MM was simply a Mod Organizer clone. Super primitive and looked reeeally ugly. It had some basic functionality, but I struggled with using it myself. This version moved the mods between an active folder and a disabled foler when toggling a mod. The mod list feature was also quite reduntant as this isnt exactly skyrim we're modding and I couldn't really justify the complexity a modlist management added. It was basically a single page application with a box on the left for enabled mods and a box on the right for disabled mods.

So, I decided to create a new project and rewrite GIMI_MM and turn it into the current layout that JASM has today. An overview of the characters and a character details page to enable and disable mods. I rewrote a lot of the code then, but still, a lot of the messy old quick code I wrote for fun is still in use today...

(Maybe I'll publish the original code just for fun one day lul)

If you ever study the JASM code you will see that the code style, and architecture is all over the place. It is what it is. Certain features were never thought of, and the scope of the application was nevers supposed to get this big. You could say there are certain parts of the code I'd rather not touch if I dont have to, like the drag and drop code, we dont talk about that here.