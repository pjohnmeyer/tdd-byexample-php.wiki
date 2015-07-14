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

