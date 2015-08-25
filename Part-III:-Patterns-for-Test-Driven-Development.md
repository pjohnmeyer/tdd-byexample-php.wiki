## Chapter 25: Test-Driven Development Patterns
* Test isolation: A test should be able to run independently of all other tests, regardless of order. This is the "I" of the "F.I.R.S.T." principles from Object Mentor per _Clean Code_. It prevents wasting time investigating false failures.
* Test data: "If there is a difference in the data, then it should be meaningful. If there isn't a conceptual difference between 1 and 2, use 1. ... don't have a list of ten items as the input data if a list of three items will lead you to the same design and implementation decisions." (Beck / Pg. 130)

## Chapter 26: Red Bar Patterns
* Learning Test: This is a great way to learn about a new library, but note that the suggesters don't discard them, but rather keep them around for testing new versions. I also like to think of these as "Expectation Tests" -- and I also encourage team members to write them against anything they are depending on, be they internally-created or third party libraries.
* Break: This is very relevant to a lot of the press about working at Amazon (versus working at Facebook) lately. What do you think about our leave policies?

## Chapter 27: Testing Patterns
* Mock Object: For PHP the "standard" lib would be [Mockery](https://github.com/padraic/mockery), although I find it generally better to hand-roll them. If you're checking too many input expectations, you might be going to far. This of course relies (generally) on some form of dependency injection. However, I've never seen somebody have "a set of tests for the Mock Object that can also be applied to the real object" (Beck / Pg. 145) -- it can't be all of them so... ?
* Broken Test: I *love* this, and did it often at my previous job.

## Read more
* [Quality Software Management / Weinberg](http://www.amazon.com/Quality-Software-Management-Systems-Thinking/dp/0932633722)