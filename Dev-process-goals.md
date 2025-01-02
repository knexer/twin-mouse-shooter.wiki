I want to do some things a certain way here, as an experiment / to learn from my past mistakes.

- Avoid polishing the turd: fixing bugs and adding polish can make bigger changes harder, and can be used to procrastinate on the same, which is a bad feedback loop to get into. Polish only when:
  - some polish is needed to figure out if something is fun
  - the bug would have to be worked around, adding tech debt / annoyance
  - releasing something
- Don't procrastinate on cross-cutting structural things for too long. Otherwise adding gameplay makes the structural things harder, which is the same bad feedback loop to get into. Examples of things that bit me previously include:
  - Saving/loading
  - Switching scenes (i.e. multiple app states like a main menu, etc)
  - Pausing/resuming
  - Making things look pretty and sound good (a big enough pile of programmer art get a bit daunting to improve)
  - Designing things outside of code and importing them; placing things using vector math in code is a bad process
- Keep track of tiny things in comments at the top of the file, medium things in bugs, big things in wiki