# How does Recommendation System work in Mesmerize

Every _published_ page in Mesmerize has a **Similar Pages** section at the end. This section lists out bunch of other pages on Mesmerize which has some similarity with the current page. This section is not added, but generated.

The basic idea is to add tags to each page. Then use those tags to relate to other pages. Whenever a page would be rendered, the tags corresponding to that page would be taken to query the pages collection to find other pages with those tags.


## First Pass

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


## An improvement

While the basic idea worked, it was, well, basic at best. While the tags did fetch the similar pages, the result list was just not interesting. There was no importance attached to the result pages.

#### Inverse Document Frequency to the rescue

May of 2021, I revisited the problem. I banked on _Inverse Document Frequency_.

_Inverse Document Frequency_ (or IDF) is a weight to measure how commonplace a word is used. In its essence, the more frequent the word across documents, the lower its score.

To adapt IDF concept for the tags, I simplified the weight calculation for each tag to a function of all the tags in all all the pages to number of occurrences of that tag. In essence:
``` math
tag_t.weight = \frac{\displaystyle\sum_{i=1}^{n} count(tag_i)}{count(tag_t)}
```

#### Explanation by example

For example, in the bellow table, we have pages and tags corresponding to those pages:

|Page|Tags|
|----|----|
|Page-A|Tag-1, Tag-2, Tag-3|
|Page-B|Tag-1, Tag-4|
|Page-C|Tag-1, Tag-2, Tag-4|
|Page-D|Tag-1, Tag-2|

Total number of tags for the 4 pages: `3 + 2 + 3 + 2 = 10`

With the weight formula applied:

|Tags|Count|Weight|
|---|---|---|
|Tag-1|4|10/4=2.5|
|Tag-2|3|10/3=3.3|
|Tag-3|1|10/1=10|
|Tag-4|2|10/2=5|

With the tag weights calculated, for each page that matched one or more tags, the respective tag weights would be totaled. So if a page would have a uncommon tag, it would score more as it's weight would be higher. In the above example, if Page-C is rendered, the recommendation list will hold:
* Page-A for matched tags Tag-1, Tag-2. Total weight is (2.5 + 3.3 = ) 5.8
* Page-B for matched tags Tag-1, Tag-4. Total weight is (2.5 + 5 = ) 7.5
* Page-D for matched tags Tag-1, Tag-2. Total weight is (2.5 + 3.3 = ) 5.8

Sorting the list by weight, the recommendation list would have:
* Page-B
* Page-A
* Page-D

While all the pages have 2 two matched tags, Tag-4 is applied only to Page-B and Page-C. This gives Page-B more importance in relevance to Page-C's recommendation list.