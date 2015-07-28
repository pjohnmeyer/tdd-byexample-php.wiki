# Preface
[Extreme Programming Explained](http://www.amazon.com/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

[Ron Jeffries](http://ronjeffries.com/)

# Introduction
[Ward Cunningham](http://c2.com/~ward/)
* New Relic... :)

# Part I: The Money Example
## Chapter 4: Privacy
One thing I always find odd about this chapter, is that he starts by making the tests more expressive, then makes the variable private. For me, if my goal is to make the variable private, I start with that -- because that will actually make the test go red. However, I can see how this might lead one to just add a `getAmount` function -- which of course is not the desire.

## Chapter 6: Equality for All, Redux
A lot of this is irrelevant, again because of the PHP default equality comparison, but the steps are still worthwhile to go through.

A question for discussion: In the example in the book -- should tests still test both types for equality? Why? Why not?

## Chapter 7: Apples and Oranges
Once again, PHP default equality comparison requires no additional code here.

## Chapter 8: Makin' Objects
The examples here are particularly difficult to map, because PHP 5 does not have the concept of return types, thus no covariant return types. [Meanwhile, in PHP 7...](https://wiki.php.net/rfc/return_types)

The easiest change I could think of, which in essence achieves the primary goal of Chapters 8, 9, and 10 -- to remove `::times` from `Dollar` and `Franc` -- is adding this to `Money`:

```php
public function times($multiplier)
{
   $child_class = get_class($this);
   return new $my_class($this->amount * $multiplier);
}
```

We haven't begun addressing removing access to `Dollar` and `Franc` yet, but we have met the pre-condition of Chapter 11:
> The two subclasses, `Dollar` and `Franc`, have only their constructors. But because a constructor is not reason enough to have a subclass, we want to delete the subclasses.
> [Beck/Pg 51]

That said, going through the exercise of making the factory functions seems worthwhile. I'll continue on `master` following the book, but branch `part1-fork` for my own path.

## Chapter 9: Times We're Livin' In

Beck once again reminds us -- these "teeny-tiny steps" are not always necessary. He specifically states:
> There is no right step size, now and forever.
> [Beck/Pg 42]

## Chapter 10: Interesting Times

Here is where relying on PHP's built-in member-wise equality bites us -- or does it? When we attempt to switch over to returning `Money` objects from the `times` methods, things go red in a way that we _can't_ fix in one fell swoop. We could write an `equals` method, but that's not idiomatic. Beck, too, encounters a step here in which he decides to back up, but our steps to recovery are a bit different.

1) Moved Franc::times up (still returning Francs)
2) Deleted Dollar::times -- Dollar tests now fail
3) Add an if check to Money::times to return correct type (could have used get_class like above as well, did this for variety).

## Chapter 11: The Root of All Evil

Here we finally do the clean-up work of deleting the Dollar and Franc classes. On Pages 52 and 53, Beck deletes a lot of test code. I'm curious if others agree. There are several arguments for deleting:

* Redundant tests are just another form of duplication
* Extra tests make the suite take longer to run
* If something is changed intentionally, there are extra tests to update

On the other hand, I personally think you do want to keep assertions around that multiplication works with multiple currencies.

### ch11-fork

The first step in eliminating the child constructors was, well, eliminating the constructors. Since PHP automatically calls a public parent constructor **with arguments** if no child constructor is present, everything stays green. pjohnmeyer/tdd-byexample-php@78c9bde177d3ba667eb7e9ab43ad94aef5899f3d

At this point... I would actually stop. I _like_ having separate classes for Dollar and Franc, even though they don't "do" anything. Some would say this is an abuse of the type system, and there are pros and cons. I just don't have a reason to delete a concrete type at this point, if the only duplication is `extends Money`.

However, one of the big pros of retaining the child constructors is that we can make it impossible to create an instance of Money. So, I'm actually going to put them back and make `Money::__construct` protected. pjohnmeyer/tdd-byexample-php@97e51bdddee23b98e6a97185876a539969898be9

For reducing tests, I'm just going to combine `testFrancMultiplication` with `testMultiplication`. pjohnmeyer/tdd-byexample-php@03fd3b6a99880bc72238fc0c7f6f9e230c1e2af6

## Chapter 12: Addition, Finally

> TDD can't guarantee that we will have flashes of insight at the right moment. However, confidence-giving tests and carefully factored code give us preparation for insight, and preparation for applying that insight when it comes.
> [Beck/Pg 56]

The key takeaway for this chapter, for me, is this bullet: "Thought carefully about the possible metaphors for our computation". This is a hallmark of OO; choice of Bank and Expression metaphors make sense (for now). I'm not sure this is the path I would take but we'll roll with it for now.

### ch12-fork
_forthcoming_

## Chapter 13: Make It

There is reliance on types in the early Java examples, so at first we'll use [`assertInstanceOf`](https://phpunit.de/manual/current/en/appendixes.assertions.html#appendixes.assertions.assertInstanceOf) instead.

## Chapter 14: Change

One of my favorite notes in this chapter, although not relevant to PHP, is the dummy implementation of `hashCode`. 0 is a terrible hash code, but it does indeed get things rolling.

## Chapter 15: Mixed Currencies

Since we're working in PHP, we don't get all of the "compiler errors" when implementing `testMixedAddition`, instead we immediately get a failed test:

    1) TestMoney::testMixedAddition
    Failed asserting that two objects are equal.
    --- Expected
    +++ Actual
    @@ @@
     Money Object (
    -    'amount' => 10
    +    'amount' => 15
         'currency' => 'USD'
     )

There's not nearly as much work to do in this Chapter because of duck typing, but we still end up adding plus to our `Expression` interface. I chose to throw an exception from the unimplemented method instead of returning null.

## Chapter 16: Abstraction, Finally

No real notes to add, except the note on fixtures.

I made a branch named `ch16-fixtures`, in which I moved a lot of the redundancy in the unit tests into `setUp` and `setUpBeforeClass` methods (arbitrarily chosen). The analog of these is `tearDown` and `tearDownAfterClass`. These methods are extremely important when a unit test needs to clean up after itself (e.g. a model UT that inserts test data into a DB).

## Chapter 17: Review

## An assignment for the class:

Write a class / module / etc. named “Game” that has two methods
* roll(pins : int) is called each time the player rolls a ball.  The argument is the number of pins knocked down.
* score() : int can be called at any point during the game to get the current score


