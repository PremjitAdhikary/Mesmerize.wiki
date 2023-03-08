# How is Search and Sort implemented in Mesmerize

The Home page has means to filter and arrange the segment cards. This is achieved by searching and sorting using the given controls.

On this page:
* [Sort](#sort)
* [Search](#search)
  * [Free Text Search](#free-text-search)
  * [Search using MQL](#search-using-mql)
  * [Published Date](#published-date)
  * [Rank](#rank)
  * [Tag](#tag)
  * [Interpreting MQL](#interpreting-mql)


## Sort


This is the easiest. The radio button on the right allows to arrange the segments in a particular order.

1. **Newest:** Arranges in _descending_ order of [published date](#published-date).
2. **Oldest:** Arranges in _ascending_ order of published date.
3. **Creator's Choice:** Arranges in _ascending_ order of [Rank](#rank).


## Search


There are two types of search one can perform. _Free Text Search_ and _Search using MQL_. Both of them are described below.


#### Free Text Search


This is the basic search. As the name suggests, all the text in the search text field is taken and matched against the segment names and [tags](#tag). Even partial matches are accepted and results returned.


#### Search using MQL


MQL (_Mesmerize Query Language_) is a DSL developed for this site. The _Search Presets_ below the search bar use MQL to filter through the segments.

1. MQL keywords are case-sensitive.
2. To run MQL, the query has to be prefixed by _mql:_
3. To search segments with specific tags, use _tag_ keyword followed by the search word. 
` mql: tag 3d `
4. If it's a search phrase, surround it by quotes. 
` mql: tag "l system" `
5. To search segments by rank, use _rank_ keyword followed by the value. 
` mql: rank 1 `
6. To search segments by published month and year, use _mth_ and _yr_ keywords followed by value in mmm or yyyy format. 
` mql: yr 2020 `
` mql: mth jan `
7. To list out the recently worked upon segments, use _latest_ keyword. 
` mql: latest `
8. In case you know the segment ids that you want to list out. 
` mql: [10013, 10028] `
9. Operators _and_, _or_ and _not_ enable construction of complex queries. Query to find out one of my favorite segment. 
` mql: yr 2019 and not (rank 3 or rank 4) `

#### Published Date


This is the date the segment was first published. The development on the segment might have been started much earlier and lot of updates might have been made later, but this date doesn't change.


#### Rank


Ranks assigned to every segment based on authors whims.
1. A big project developed from scratch. Awesome in all ways.
2. A medium project developed from scratch. Usually very good to look at.
3. A small project developed from scratch, ok to look at. Or a medium to big good to look at project, inspired from somewhere/someone.
4. Everything else.


#### Tag


Every segment has certain tags assigned to it. This is for the recommendation system to work (the recommendation system enables the _Similar Pages_ segment). There is no limit to the number of tags a segment can have.


#### Interpreting MQL


An interpreter was written to interpret this DSL to filter the segments and come up with results. The interpreter uses the following grammar:
* expr: term ( (and | or) term )*
* term: ( not term ) | ( ids | latest | tag | rank | month | year ) | (LPAREN expr RPAREN)
* ids: [ ID, ID, ID ]
* latest: (latest)
* tag: (tag) word
* rank: (rank) ( 1 | 2 | 3 | 4 )
* month: (mth) ( jan | feb | ... | dec )
* year: (yr) ( dddd )

Where _word_ is any string. If a string is enclosed in quotes, the spaces in it are not ignored and the whole enclosed string is taken as one word.

