# How does Recommendation System work in Mesmerize

Every _published_ page in Mesmerize has a **Similar Pages** section at the end. This section lists out bunch of other pages on Mesmerize which has some similarity with the current page. This section is not added, but generated.

The basic idea is to add tags to each page. Then use those tags to relate to other pages. Whenever a page would be rendered, the tags corresponding to it would be taken to query the pages collection to find others with those tags.

On this page:

* [The First Pass](#the-first-pass)
  * [Iteration 1 Explanation by Example](#iteration-1-explanation-by-example)
* [An Improvement](#an-improvement)
  * [Inverse Document Frequency to the rescue](#inverse-document-frequency-to-the-rescue)
  * [Iteration 2 Explanation by Example](#iteration-2-explanation-by-example)
* [Further Fine Tuning](#further-fine-tuning)
  * [Incorporating Term Frequency](#incorporating-term-frequency)
  * [Iteration 3 Explanation by Example](#iteration-3-explanation-by-example)
  * [Tag Groups](#tag-groups)
  * [The Recommendations](#the-recommendations)


## The First Pass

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

#### Iteration 1 Explanation by Example

For example, in the below table, we have pages and tags corresponding to those pages:

###### Table Pages and Tags

|Page|Tags|
|----|----|
|Page-A|Tag-1, Tag-2, Tag-3|
|Page-B|Tag-1, Tag-4|
|Page-C|Tag-1, Tag-2, Tag-4, Tag-7|
|Page-D|Tag-1, Tag-2|
|Page-E|Tag-5, Tag-6|
|Page-F|Tag-5, Tag-7|

If Page-C is rendered, the recommendation list will hold:
* Page-A
* Page-B
* Page-D
* Page-F

Tag-1 is matched for Page-A, Page-B and Page-D while Tag-7 matches Page-F. Tag-2 and Tag-4 also matches pages but they are already covered by Tag-1.

## An Improvement

While the basic idea worked, it was, well, basic at best. The tags did fetch the similar pages, but the result list was just not interesting. There was no importance attached to the result pages.

#### Inverse Document Frequency to the rescue

May of 2021, I revisited the problem. I banked on _Inverse Document Frequency_.

_Inverse Document Frequency_ (or IDF) is a weight to measure how commonplace a word is used. In its essence, the more frequent the word across documents, the lower its score.

To adapt IDF concept for the tags, I simplified the score calculation for each tag to a function of all the tags in all the pages to number of occurrences of that tag.
``` math
tag_t.score = \frac{\displaystyle\sum_{i=1}^{n} count(tag_i)}{count(tag_t)} \quad \textrm{ (Equation 1)}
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

#### Iteration 2 Explanation by Example

For example, in the [table](#table-pages-and-tags) laid out in the above example, total number of tags for the 6 pages: 
`3 + 2 + 4 + 2 + 2 + 2 = 15`

With the score formula (Equation 1) applied:

###### Table Tag Scores

|Tags|Count|Score|
|---|---|---|
|Tag-1|4|15/4=3.75|
|Tag-2|3|15/3=5|
|Tag-3|1|15/1=15|
|Tag-4|2|15/2=7.5|
|Tag-5|2|15/2=7.5|
|Tag-6|1|15/1=15|
|Tag-7|2|15/2=7.5|

With the tag scores calculated, for each page that matched one or more tags, the respective tag scores would be totalled. So if a page would have a uncommon tag, it's total score would be higher. In the above example, if Page-C is rendered, the recommendation list will hold:
* Page-A for matched tags Tag-1, Tag-2. Total score is (3.75 + 5 = ) 8.75
* Page-B for matched tags Tag-1, Tag-4. Total score is (3.75 + 7.5 = ) 11.25
* Page-D for matched tags Tag-1, Tag-2. Total score is (3.75 + 5 = ) 8.75
* Page-F for matched tag Tag-7. Total score is 7.5

Sorting the list by score, the recommendation list would have:
* Page-B
* Page-A
* Page-D
* Page-F

While all the pages have 2 two matched tags, Tag-4 is applied only to Page-B and Page-C. This gives Page-B more importance to Page-C in it's recommendation list.


## Further Fine Tuning

While _IDF_ did promote the more important pages up the list, the top most results were not always relevant to the page in question. In the previous example, suppose Tag-2 refers to _perlin noise_, and let's also suppose that Page-A and Page-C has most of it's subject on _perlin noise_, while Page-D has a minimal mention of _perlin noise_. In this case, the recommendation list for Page-C should have Page-A on the top, followed by Page-B and then Page-D.

#### Incorporating Term Frequency

I know, I know, we already have IDF, how far can TF be? March of 2023 I put it into the mix.

_Term Frequency_ (or TF) is simply the measurement of how frequently a term occurs within a document.

To adapt TF concept for them, I added a weight element to the tags associated to each page. The IDF score (from previous section) is passed through a logarithmic function and then multiplied to the tag weight to come up with a relevant score. Then the tag scores are totalled to come up with page score.

``` math
tag_t.score = (pageToRender.tag_t.weight + page.tag_t.weight) \times \log_{10}\Bigg(\frac{\displaystyle\sum_{i=1}^{n} count(tag_i)}{count(tag_t)}\Bigg)  \quad \textrm{ (Equation 2)}
```

``` math
page.score = \sum_{i=1}^{n} matchedTag_i.score  \quad \textrm{ (Equation 3)}
```

Then the calculated scores are applied to order the query result.


#### Iteration 3 Explanation by Example

For example, in the below table, we have pages and tags corresponding to those pages updated with associated weights:

###### Table Pages and Weighted Tags

|Page|Tags|
|----|----|
|Page-A|Tag-1 (wt:1), Tag-2 (wt:3), Tag-3|
|Page-B|Tag-1 (wt:1), Tag-4 (wt:3)|
|Page-C|Tag-1 (wt:1), Tag-2 (wt:5), Tag-4 (wt:3), Tag-7 (wt:1)|
|Page-D|Tag-1 (wt:1), Tag-2 (wt:1)|
|Page-E|Tag-5 (wt:2), Tag-6 (wt:1)|
|Page-F|Tag-5 (wt:2), Tag-7 (wt:1)|

The score formula (Equation 1) applied through logarithmic function:

###### Table Weighted Tag Scores

|Tags|Count|Score(log<sub>10</sub>)|
|---|---|---|
|Tag-1|4|log<sub>10</sub>(3.75)&cong;0.574|
|Tag-2|3|log<sub>10</sub>5&cong;0.699|
|Tag-3|1|log<sub>10</sub>15&cong;1.176|
|Tag-4|2|log<sub>10</sub>(7.5)&cong;0.875|
|Tag-5|2|log<sub>10</sub>(7.5)&cong;0.875|
|Tag-6|1|log<sub>10</sub>15&cong;1.176|
|Tag-7|2|log<sub>10</sub>(7.5)&cong;0.875|

With these numbers up, using equation 2 and 3 in the above example, if Page-C is rendered, the recommendation list will hold:
* Page-A for matched tags:
  * Tag-1 score: (1 + 1) &times; 0.574 = 1.148
  * Tag-2 score: (5 + 3) &times; 0.699 = 5.592
  * Total score: 6.74
* Page-B for matched tags:
  * Tag-1 score: (1 + 1) &times; 0.574 = 1.148
  * Tag-4 score: (3 + 3) &times; 0.875 = 5.25
  * Total score: 6.398
* Page-D for matched tags:
  * Tag-1 score: (1 + 1) &times; 0.574 = 1.148
  * Tag-2 score: (5 + 1) &times; 0.699 = 4.194
  * Total score: 5.342
* Page-F for matched tag:
  * Tag-7 score: (1 + 1) &times; 0.875 = 1.75 (also the total score)

Sorting the list by score, the recommendation list would have a much more relevant:
* Page-A
* Page-B
* Page-D
* Page-F


#### Tag Groups

With the TF-IDF (adapted for this problem) applied to the solution, I also applied tag groupings. For example, _holi_ and _diwali_ tags would be part of _festival_ tag group. So when a page is rendered which has _holi_ as a tag, the recommendation should have pages with _diwali_ tag also pushed up in the list.

The way this is implemented is that all tags part of a group would have a parent tag to indicate its group. In the above example, both _holi_ and _diwali_ would have _festival_ as its parent tag. Any page with _holi_ tag would have _fesival_ tag added to it with a weight. This is set to be a fourth of it's child tag weight. This is done so that while tags which belong to a group does have some weight, the score is not skewed too far in favour of them. This becomes all the more important when tags are part of groups which are part of some bigger group. For example, _circle_ and _curve_ have _geometry_ as its parent while _geometry_ has _math_ as it's parent.

```mermaid
graph TD;
   festival-->holi
   festival-->diwali
   math-->geometry
   math-->trigonometry
   geometry-->curve
   geometry-->circle
   trigonometry-->wave
   math-->pythagoras
   math-->prime
```

But that doesn't mean that all tags will be grouped. Tags like _3d_, _game_, don't belong to any group.


#### The Recommendations

With all the above, the recommendation started to look a lot more relevant.

Along with just the vanilla list (ordered of course), I also added a small _why?_ where it lists out the reason(s) for being on the list. This was as simple as to add a descriptive text against each of the tags and putting it out.


