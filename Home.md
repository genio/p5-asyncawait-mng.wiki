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
* Implement ```await``` on non-ready ```Future```s
  * ```static OP *pp_await(pTHX)```
    * suspend the sub by making it return a new (unready) future
    * When the awaiting future becomes ready, the suspended sub will now resume, carrying on where it left off because now the await expression returns, and the sub continues
* Forbid the use of the ```await``` keyword outside of an ```async``` sub
  * ```static int await_keyword_plugin(pTHX_ OP **op_ptr)```

## 2017-04-27 Update
1. One [RT](https://rt.cpan.org/Ticket/Display.html?id=121264) was entered to fix dependencies. Will be remedied soon.
1. A few attempts to implement ```await``` on non-ready ```Future```s were made but a working solution is yet to present itself.