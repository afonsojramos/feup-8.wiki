# Sprint 2 wrap-up artifacts

Sprint 2 close on October 30th 2018. We reunited with the Product Owner via skype and produced the three following artifacts in order to fully close the iteration and in order to plan for the next one, which started on that same day.

## Sprint Review

The sprint review was conducted with the PO. We showed him that we had implemented all features we had planned to do on that sprint, but still had some trouble bringing together all the parts. This caused us to not close those features' issues, even when they were approved by the PO. The PO told us that he was already expecting us to not being able to fully complete the iteration due to the nature of the items themselves, and that he was very satisfied with the work done.


### What was done

We had two main objectives this sprint: implement the items appointed by the PO and introduce CI tools to our project. Both were largely implemented, though not to perfection. 

As said above, the PO approved all items: the listing of exercises on FEUP-8, the solve exercise interface on the same platform and the execution of the student exercises on the server.

The CI was implemented both for the Web and FEUP-8 components, and it validates the build and the automated testing. A sizeable part of the sprint was also spent developing unit tests for both the new and previously implemented functionalities, in all the components of the project.

All in all, the team considers that it implemented about 90% of all the artifacts we committed ourselves to do.


### What was not done

As previously mentioned, the items were not fully closed because we had trouble bringing them together. We finished all three components of the items in time - FEUP-8 functionalities, the server-side execution of Lua scripts and the API to communicate between both - but we couldn't quite join them all in time (the reason for this lack of completeness can be found on the sprint retrospective below). 

The CI is also not entirely optimal, as it lacks coverage testing. Coverage testing has been implemented locally for the Web server, but we still need to configure it on the Dockerfile. The coverage for the FEUP-8 component is still under research, as getting code coverage reports on C programs takes considerable effort.


### Closed PBIs and Increment description

Closed PBIs list and increment description can be found in changelog.md, at the repository's root.


## Sprint Retrospective

The sprint retrospective was done together with the PO. We can classify all the agreed points in four main categories:

### What went well

The team considers that the items in this iteration were relatively easy to implement. Developing a new view in FEUP-8's user interface proved to be easier than expected, and the idea proposed by the PO in the beginning of the sprint - run the Lua exercises on the server rather than on FEUP-8 - proved to be excellent advice. That allowed us to implement a robust and fault-tolerant system to evaluate the student's code, including timeouts and error messages specific for when a student's code has an infinite loop. The API proved to be more challenging than the rest, but it produced good results in the end as well.

The CI tools, despite having taken way too long to setup, proved to be an invaluable resource in the end.


### What went wrong

As it has already been said, we had trouble bringing everything together in the end. This happened not by erroneous estimation of the PBIs, but rather because our requirements changed mid-sprint. We had, in the beginning, intended to first implement all PBIs and, if there was time left in the end, start with the CI. However, since we were told mid-sprint that the CI had to be operational already by the end of this sprint, we had to shift efforts to that component, which jeopardized the development of the PBIs. 


### What should we keep doing

The team considers that the current practices are all adding value to the project. The usage of a development branch besides master proved to be very beneficial, and we will continue to use it. The team has also improved the communication channels since the last sprint and intends to continue to do so. We now share a common vision (through up-to-date acceptance tests and mockups) and each merge request has now reasonable discussion and documentation as needed.

### What should we improve

The team sees some room to improve on certain topics. First, we sometimes have to wait over a day for merge requests to be approved. This would be fine when a merge request requires an in-depth discussion or has to be sent back to fix something, but there are many uncontorversial yet important merge requests that could benefit a lot from being approved as soon as possible. The team also considers that some of our commits don't have the best descriptions. Finally, we need to be even more prepared for unforeseen events, such as the one that happened during this sprint.

We can summarize what was written above in the following **action points**:

- Reduce merge request approval times
- Improve commit descriptions
- Fully finish all items in a sprint regardless of what happens

## Sprint Planning for the 3rd sprint

It was agreed with the PO that the third sprint would be about wrapping up the development of the main functionalities of FEUP-8, as well as to solidify our development environment by having fully operational CI (with coverage), Linters, automated deployment to production and automated acceptance tests (as much as that is possible in an user interface like the one in FEUP-8).

As such, we will be wrapping up the items from the last sprint (#40, #46, #25, #7 and #16), which shouldn't take more than a couple days, and then implement item #18, which is the last core feature of the FEUP-8 component.

For the development environment, we have created some items (#66, #55, #56, #65 and #67) in order to setup our development environment.

The total estimated weight of the new items is 20 out of 20, in what we consider to be a confortable, slightly overestimated approach. The weight of the items left over from the previous iteration is neglectable, as they were already mostly finished.

## End-of-project estimative

We have also discussed with the PO the long-term plans for the project. We determined that the 4th iteration will focus on the implementation of most, if not all, of the Web features, as the FEUP-8 component will already be stable and functional by that point. Both us and the PO believe that the Web features can be done in a single sprint, as all members of the team are already very well familiarized with that technology and because our design and functionalities on that side will be extremely simple and straightforward. The fifth iteration will be used for low-priority items that introduce quality-of-life improvements to the platform, but which are not very important to the final result. It is believed by both of us that by the estimated deadline, the 17th of December 2018, we will have a sound product that, in the worst case scenario, can perform all the main features with decent quality and, in the best case scenario, be a fully functional platform with an excellent user experience.

## Burndown chart

This was the second sprint burndown chart, since we are using a development branch, where it only goes into the master branch after full approval by the Product Owner, which doesn't show our progress over time, but shows our overall success.

![Burndown Chart](uploads/7eff6c1f6816df327757790a8abb477d/image.png)
