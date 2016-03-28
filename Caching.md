Compiler routes serve many purposes.

1. Manage incoming routes and variations thereof. For example, HTML-like routes can also be accessed via .htm and .html. Index pages can be accessed via website.com, website.com/, website.com/index, website.com/index.html and website.com/index.html.

2. Remove routes when a file is deleted.  

3. Invalidate cache when a file or database file has been changed.

Rather than keeping track of every possible route, we will instead use route normalization.