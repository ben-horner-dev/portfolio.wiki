[frontend](../wiki/packages) / ExploreCache

# ExploreCache

## Remarks

This module serves as an entry point for the caching functionalities used in the explore feature of the application.
It re-exports all the exports from the `cache` and `chatHistory` modules, allowing for a streamlined import process.
This design pattern helps in organizing related functionalities under a single namespace, making it easier to manage and maintain.

## References

### Cache

Re-exports [Cache](../wiki/lib.explore.cache.cache.Interface.Cache)

***

### getCache

Re-exports [getCache](../wiki/lib.explore.cache.cache.Function.getCache)

***

### readCacheHistory

Re-exports [readCacheHistory](../wiki/lib.explore.cache.chatHistory.Function.readCacheHistory)

***

### writeChatHistory

Re-exports [writeChatHistory](../wiki/lib.explore.cache.chatHistory.Function.writeChatHistory)
