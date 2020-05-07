Q: why am I trying to do non wiki stuff in the GitHub wiki?

A: ...

# Doc in wiki with tools

I would like to write documents in the GitHub wiki, and have tools that can extract a subset of the wiki pages and create a nice printed PDF of them.

As an alternative to having an AsciiDoc document in a repo blob, with a separate wiki.
* if I did this I would want to be crosslinking between the wiki and repo blob all the time - and as far as I can tell, the syntax to do that is unpleasant.

If I write a doc in the wiki, I would want to version the wiki and tools together.
* it's a pain to have to check out wiki and associated repo separately.
* e.g. make the tools a submodule of the wiki 
   * making the wiki a submodule of the tools loses, because the tools may be shared between many wikis.

# want subdirectories / subwikis (FAIL)



