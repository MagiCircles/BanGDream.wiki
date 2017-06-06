# Welcome
If you're a developer and you would like to get the cards of the game in a convenient format, we provide a public REST API to get the cards and members!

**We'd love to talk to you!** If you're creating or you plan to create something that uses our API, [contact us](http://bandori.party/about/#contact) so we can help you, give you feedback, ideas, and even promote it when you're ready.

If you would like to get more data that is not available in the current API, [contact us](http://bandori.party/about/#contact) and we will see what we can do for you ;)

If you would like to contribute, see the [contribute page](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/Contribute).

_Note that since we provide this service for free, unfortunately, we cannot 100% guarantee its uptime. However, we believe our architecture is reliable enough to be used in a production environment._

## Technical Notes
It returns **JSON objects** that you can easily parse and use in your own tools or services, using any programming language or library. It enables CORS, so you can use it in Javascript as well.

###### Missing or null fields
The guaranteed JSON fields are marked with :white_check_mark:. You can consider that **any other field might be null**. The site is purposely very permissive in that matter, since we might not have all the information or users might not want to fill everything. We recommend you to make sure that your service works no matter what's missing.

###### Fields and Parameter Types
* `String` may contain unicode characters, such as Japanese characters but not only.
* `Int` is an integer that contains whole numbers.
* `Boolean` in JSON are represented using `true` and `false`, but boolean values given as parameters in your requests are expected to be `True` or `False`.

## Endpoints and Methods
###### Girls Band Party Game
1. **[[Cards|API Cards]]**
   - [Objects](https://github.com/SchoolIdolTomodachi/BanGDream/wiki/API-Cards#objects)
   - [Methods](https://github.com/SchoolIdolTomodachi/BanGDream/wiki/API-Cards#methods)
2. **[[Members|API Members]]**
   - [Objects](https://github.com/SchoolIdolTomodachi/BanGDream/wiki/API-Members#objects)
   - [Methods](https://github.com/SchoolIdolTomodachi/BanGDream/wiki/API-Members#methods)