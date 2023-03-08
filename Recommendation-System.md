# How does Recommendation System work in Mesmerize

Every _published_ page in Mesmerize has a **Similar Pages** section at the end. This section lists out bunch of other pages on Mesmerize which has some similarity with the current page. This section is not added, but generated.

The basic idea is to add tags to each page. Then use those tags to relate to other pages. Whenever a page would be rendered, the tags corresponding to that page would be taken to query the pages collection to find other pages with those tags.


### First Pass

The initial implementation was quite simple and very much as-is the basic idea. The below code is just a mock up, but expresses the idea:
``` javascript
let recommededPagesSet = new Set()
pageToRender.tags
     .forEach(tag => 
        pages
          .filter(page => page.tags.includes(tag))
          .forEach(page => recommededPagesSet.add(page))
      );
```

### An improvement

While the basic idea worked, it was, well, basic at best. While the tags did fetch the similar pages, the result list was just not interesting. There was no importance attached to the result pages.

May of 2021, I revisited the problem. I banked on _Inverse Document Frequency_.

_Inverse Document Frequency_ (or IDF) is a weight to measure how commonplace a word is used. In its essence, the more frequent the word across documents, the lower its score.

To adapt IDF concept for the tags, I simplified the weight calculation for each tag to a function of all the tags in all all the pages to number of occurrences of that tag. In essence:
``` math
tag_t.weight = \frac{\displaystyle\sum_{i=1}^{n} count(tag_i)}{count(tag_t)}
```

_explain with a table_

With the tag weights calculated, for each page that matched one or more tags, the respective tag weights would be totaled. So if a page would have a uncommon tag (eg. mcu), it would score more as it's weight would be high.