# the tui is just a document 

Recently I realized I was missing a bunch of GitHub Issues people were posting on my repos because apparently I don't automatically receive an email.
So to resolve this problem I decided it would be convenient to make a TUI so I can see an overview in the terminal the commits I made 
Typing it up I figured the TUI I wanted would look something like this:
```
ghview rohanadwankar
issues 9 │ prs 0 │ reviews 0 │ mentions 0
  repo               id       title            author           updated
* RohanAdwankar/oxdr #30      [bug] Image Uplo RohanAdwankar    2025-11-28
* RohanAdwankar/oxdr #27      [feature] html n RohanAdwankar    2025-11-28
```
So to implement this I would need to add vim style navigation and copy paste and a couple other things. 
Being lazy, it then occurred to me that I would have to do all this just to copy the same things I can already do in my editor itself.
Why do we build all these TUIs when we could just use our editor themselves?
One answer is intuitive, that TUIs are portable across platforms and setups.
You get an executable and then you run it without having to worry about having the same vim plugin as the other person.
So irrespective of how this new program would be implemented it would need to be able to accommodate not only cross platform users but also cross editor users. 
There is an infinite amount of editors so unlike platforms having the program manager all possible editors is unfeasible.
So the next logical step would be we split the program in 2, 1 program is an executable that handles the backend program logic and thus can run anywhere, and the second program just handles the frontend viewing and user interaction.
In our github TUI case this means the backend will be a background process writing the ghview.md file which will include the markdown table. 
From there the frontend (the user's editor) can open links and edit text and navigate around as they always do. This is great for seeing the issues, but part of the inherent goal of a TUI is to keep the screen minimal so what if the user wanted to see the PRs they need to review?
In a TUI this would be implemented by hitting a key or navigating to the PRs tab and clicking enter. 
However if we are in the scope of the editor process we can not guarantee these inputs will do the preferred action.
Of course in nvim we could just resolve this by having a plugin but that defeats the goal of simply having an editor. 
How do we resolve this problem?
Once more, we can go back to the question of ownership.
Instead of having the editor own displaying the UI and user interaction, only have it manage displaying the UI. 
That means the backend can sit and watch the file, detect any change to the file state, and then perform the action.
Here things get a bit more dicey because this will introduce friction since the user otherwise would just directly hit a key, but now they have to hit a key and then also save the file. If there is an autosave then there is also the latency that introduces.
So to evaluate whether this issue is a show stopper lets step away from ghview and find an application we can write in a file where latency matters more.
Lets make a bullet hell game in a text file. I hope this tangent doesn't take too long (it will).
The idea is this we have a character we need to control and it needs to avoid projectiles and also blast new projectiles at enemies. 
There would need to be many moving parts because the enemies need health bars and the bullets need to be rendered constantly.
It's intuitive how to do the rendering since the editor will just have a grid of characters open, but what's not intuitive is how the inputs would be performed.
For example where would the cursor sit?
Sketching it out (or in this case typing), the answer would be something like this:
```
[    input field    ]
---------------------
[                   ]
[                   ]
[game rendering area]
[                   ]
[                   ]
---------------------
```
This means the program needs to delete the contents of the input field as fast as it can so that the field doesn't fill up and then rerender the game area.
It also means the program needs to protect the contents of the game rendering area from user manipulation and also initialize the game state.
However even with this idea there still would be problems because nvim will certainly complain about the file being changed prior to the write.
One solution could be to have 1 file for input and another file for rendering but that would defeat the point of making it easier.
I think this might be a dead end because I don't know if there is any solution where we can resolve to since the nvim editor problem will always result in conflicts with the file system.
