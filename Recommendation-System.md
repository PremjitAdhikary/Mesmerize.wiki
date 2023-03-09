# How does Recommendation System work in Mesmerize

Every _published_ page in Mesmerize has a **Similar Pages** section at the end. This section lists out bunch of other pages on Mesmerize which has some similarity with the current page. This section is not added, but generated.

The basic idea is to add tags to each page. Then use those tags to relate to other pages. Whenever a page would be rendered, the tags corresponding to that page would be taken to query the pages collection to find other pages with those tags.


## First Pass

The initial implementation was quite simple and very much as-is the basic idea. The below code is just a mock up, but expresses the idea:
``` javascript
function getrecommededPages(pageToRender) {
   let recommededPagesSet = new Set()
   pageToRender.tags
     .forEach(tag => 
        pages
          .filter(page => page != pageToRender && page.tags.includes(tag))
          .forEach(page => recommededPagesSet.add(page))
      )

   return Array.from(recommededPagesSet)
}
```


## An Improvement

While the basic idea worked, it was, well, basic at best. While the tags did fetch the similar pages, the result list was just not interesting. There was no importance attached to the result pages.

#### Inverse Document Frequency to the rescue

May of 2021, I revisited the problem. I banked on _Inverse Document Frequency_.

_Inverse Document Frequency_ (or IDF) is a weight to measure how commonplace a word is used. In its essence, the more frequent the word across documents, the lower its score.

To adapt IDF concept for the tags, I simplified the score calculation for each tag to a function of all the tags in all all the pages to number of occurrences of that tag. In essence:
``` math
tag_t.score = \frac{\displaystyle\sum_{i=1}^{n} count(tag_i)}{count(tag_t)}
```

Then the calculated scores are applied to order the query result from the basic idea.
``` javascript
function getrecommededPages(pageToRender) {
   let scoreMap = new Map()
   pageToRender.tags
     .forEach(tag => 
        pages
          .filter(page => page != pageToRender && page.tags.includes(tag))
          .forEach(page => scoreMap.has(page) ? 
                             scoreMap.set( page, scoreMap.get(page) + tag.score) ) : 
                             scoreMap.set( page, tag.score )
      );

   return Array.from(scoreMap.keys())
                  .sort((a, b) => scoreMap.get(b) - scoreMap.get(a))
}
   
```

#### Explanation by Example

For example, in the bellow table, we have pages and tags corresponding to those pages:

|Page|Tags|
|----|----|
|Page-A|Tag-1, Tag-2, Tag-3|
|Page-B|Tag-1, Tag-4|
|Page-C|Tag-1, Tag-2, Tag-4|
|Page-D|Tag-1, Tag-2|

Total number of tags for the 4 pages: `3 + 2 + 3 + 2 = 10`

With the score formula applied:

|Tags|Count|Score|
|---|---|---|
|Tag-1|4|10/4=2.5|
|Tag-2|3|10/3=3.3|
|Tag-3|1|10/1=10|
|Tag-4|2|10/2=5|

With the tag scores calculated, for each page that matched one or more tags, the respective tag scores would be totaled. So if a page would have a uncommon tag, it's total score would be higher. In the above example, if Page-C is rendered, the recommendation list will hold:
* Page-A for matched tags Tag-1, Tag-2. Total score is (2.5 + 3.3 = ) 5.8
* Page-B for matched tags Tag-1, Tag-4. Total score is (2.5 + 5 = ) 7.5
* Page-D for matched tags Tag-1, Tag-2. Total score is (2.5 + 3.3 = ) 5.8

Sorting the list by score, the recommendation list would have:
* Page-B
* Page-A
* Page-D

While all the pages have 2 two matched tags, Tag-4 is applied only to Page-B and Page-C. This gives Page-B more importance in relevance to Page-C's recommendation list.


## Further Fine Tuning

While _IDF_ did promote the more important pages up the list, the top most results were not always relevant to the page in question. In the previous example, suppose Tag-2 refers to _perlin noise_. Let's also suppose that Page-A and Page-C has most of it's subject on _perlin noise_, while Page-D has very minimal part on _perlin noise_. In this case, the recommendation list for Page-C should have Page-A on the top, followed by Page-B and then Page-D.

#### Incorporating Term Frequency

I know, I know, we already have IDF, how far can TF be? March of 2023 I put it into the mix.

_Term Frequency_ (or TF) is simply the measurement of how frequently a term occurs within a document.

To adapt TF concept for the tags, I added a weight element to the tags associated to the page. The IDF score (from previous section) is passed through a logarithmic function and then the multiplied to the tag weight to come up with a relevant score. Then the tag scores are totaled to come up with page score.

``` math
tag_t.score = (pageToRender.tag_t.weight + page.tag_t.weight) \times \log_{10}\Bigg(\frac{\displaystyle\sum_{i=1}^{n} count(tag_i)}{count(tag_t)}\Bigg)
```

``` math
page.score = \sum_{i=1}^{n} matchedTag_i.score
```

Then the calculated scores are applied to order the query result.