# Future::AsyncAwait

## Notable Links:
* [Future::AsyncAwait](https://metacpan.org/pod/Future::AsyncAwait)
* [Bazaar Repo](http://bazaar.leonerd.org.uk/perl/Future-AsyncAwait/)
* [RT Issue List](https://rt.cpan.org/Public/Dist/Display.html?Name=Future-AsyncAwait)
* [IRC Chat](https://chat.mibbit.com/?channel=%23io-async&server=irc.perl.org)

## Purpose:
This will be a living document that will get updated *every Thursday* evening to account for any contributions or advancements made on the project until it is no longer deemed necessary.

## How to Contribute:
1. Read through the questions and comments posed here.
1. Research and help find documentation or answers for any of the questions posed here.
1. Provide use cases (good edge cases, etc.) to test against [BANANA example](https://github.com/zerobias/telegram-mtproto/issues/40#issuecomment-294008076)

You can respond with comments here, emails directly to Paul Evans, RT tickets, IRC chat, or really, any other method of communication you like.

Anyway that you can find to contribute to the project would be appreciated.

## Questions that need answering:
1. How do you communicate context (list/scalar/void) into an ```async``` sub?
1. Do you make effort to preserve ```@_``` over an ```await``` pause? (consider signatures)
1. How should ```local``` behave around ```async```/```await``` deferral?

## TODOs:
* Expand the implementation of ```await``` on non-ready ```Future```s:
  * The value and mark stacks - ```[1, 2, await $f_three, 4, 5]```
  * Pad variables - ```my $x = 123; await $f; return $x```
  * ```await``` during blocks, loops, other contextual constructs
  * Consider the save stack - how should ```local``` even work though? See above
* Forbid the use of the ```await``` keyword outside of an ```async``` sub
  * ```static int await_keyword_plugin(pTHX_ OP **op_ptr)```
* Clean up the memory leaks

## 2017-04-27 Update
1. [RT #121264](https://rt.cpan.org/Ticket/Display.html?id=121264) was entered to fix dependencies. Will be remedied soon.
1. A few attempts to implement ```await``` on non-ready ```Future```s were made but a working solution is yet to present itself.

## 2017-05-08 Update
1. Added ```Future``` as a dependency which will solve [RT #121264](https://rt.cpan.org/Ticket/Display.html?id=121264)
1. Made initial inroads into a deferred-CV with suspend and resume pairs, to implement awaiting. It works for a single trivial unit-test case but will still fail for any real-world example.