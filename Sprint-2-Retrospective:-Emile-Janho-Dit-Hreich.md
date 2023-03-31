## Goal of the sprint

My goals for this sprint were to support music sharing from spotify, implement the UI of the activity for sharing music and implement the UI of the music sharing page.

I managed to implement the support of music sharing. However, I've had a lot of trouble with the spotify API. I ran into lots of deprecated libraries and tools which was an obstacle to achieving all tasks.

## Evaluation

Last week I stated in my retrospective that I needed to look into the tools and technologies in depth before defining and assigning myself to some tasks. I did this for this sprint which helped a lot despite the fact that I ran into unplanned problems. I think that using APIs of music providers is a very particular case that is non-trivial, when we finally move on to other tasks, this technique will work well.

Besides, I struggled with the testing of my implementation because the mechanism consists in launching our application from an external intent which we have no control of. About 50% of my time was dedicated to figuring out what was the best technique to test such mechanisms (and this remains unclear until now. I also collaborated with Yasmin to find suitable ways for testing. I'll ask the TA for advise during Friday's session). But in general, for next sprints, I would really consider doing Test Driven Development. In our case with Orkest, and given that we never implemented such an application, I think that writing the tests beforehand will drastically clarify and give insight on the architecture of an implementation. 