I want to do some things a certain way here, as an experiment / to learn from my past mistakes.

- Avoid polishing the turd: fixing bugs and adding polish can make bigger changes harder, and can be used to procrastinate on the same, which is a bad feedback loop to get into. Polish only when:
  - some polish is needed to figure out if something is fun
  - the bug would have to be worked around, adding tech debt / annoyance
  - releasing something
  - it's the most efficient way to make the game better, and I need to feel good about it to keep momentum (try to use this sparingly!)
- Don't procrastinate on cross-cutting structural things for too long. Otherwise adding gameplay makes the structural things harder, which is the same bad feedback loop to get into. Examples of things that bit me previously include:
  - Saving/loading
  - Switching scenes (i.e. multiple app states like a main menu, etc)
  - Pausing/resuming
  - Making things look pretty and sound good (a big enough pile of programmer art get a bit daunting to improve)
  - Establishing a workflow for designing scenes/composite objects outside of code and importing them; writing code that does vector math is a terrible process for many things
- Keep track of tiny things in comments at the top of the file, medium things in bugs, big things in wiki