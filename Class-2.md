What can you put inside props?

Props are like little gifts or packages you pass between components. Inside these packages, you can have:

Basic stuff like words (strings), numbers, true/false values (booleans).
Lists (arrays) or more complex packages (objects).
Actions or tasks (functions) that you want a component to do.
Even other React components, like little pre-made blocks you've built!
What's the difference between props and state?

Think of props and state like this:

Props: They're like instructions given to a toy (component). You can't change the instructions once you've given them.
State: It's like a toy's internal battery-powered mechanism. The toy can change its own state (like switch on/off, move faster/slower), but you, as someone playing with it, can't directly change it.
When does our app redraw or refresh itself?

Imagine your React app as a drawing. Sometimes parts of the drawing need a little update. This happens when:

You change the inner workings or state of a component.
You give new instructions (props) to a component.
The bigger picture (parent) updates, which might cause the smaller parts (children) to update too.
Some special actions or conditions can also force a refresh.
What are some examples of things we can keep in state?

State is like a component's personal diary. Here are things you can jot down in it:

Info from forms: like what you type, which boxes you tick.
Whether to show or hide something: like a popup or dropdown menu.
Data from the internet: like a list of movies or songs.
User choices: like which tab they've clicked on or the volume level of a video.