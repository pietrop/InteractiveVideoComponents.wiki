# components manipulate
These are a mix of autoEdit and quickQuote components. 

## Select text - quickQuote
Selecting html words span elements, should return json of selection.

for single transcript(ie quickQuote), identifying id of first word, and id of last word. 
can then get the range of words in hypertranscript json.

once we have that range / section of hypertranscript json as it's own collection of words, we can get first and last timecode if we want to trim the video, or get all text in words, if need to make a string out of it etc..
calculate time duration of selection etc..(ie twteeter video api < 30 or less 2 min for special accounts)
calculate number of characters in selection (ie for tweet validation(less 140))

see `hypertranscript_select.ejs` for current implementation. 

TODO: Needs a lot fo refactoring, removing Jquery. 
Aimining for more clarity in the code.
better grasp of selection and range object when manipulating the dom.

also this needs to work both whith or without and across `<section>`  tags if present.(section tags might not be present if speaker diarization not present(ie only one speaker))
<!-- althou in that case whole speech should be included into one section -->

<!-- should also work for multiple transcript(ie in autoEdit) in which case seleciton becomes draggable (?) and retains transcript id-->

## Manipulation  - autoEdit

### transcripts -> paperedit drag and drop

dragging multiple words from transcript into paper edit as paper cuts. 
papercuts can then be re organised in different orders, at word level granularity.

papercuts have id of transcript they belong to.

[At the moment have a version using JQuery multisortable working](http://jsfiddle.net/pietrops/eo4najce/)

However you have to press `cmd`+ `click` on the word you want to select and `shift`+ `click` on the next word you want to select, to select a range. and that's not very intuitive.

also has keyboard shortcut to move selection at end of paper edit.


#### Paper edit outline
Paper edit needs an outline to give structure to words added to it.
ie intro, conclusion, etc..
perhaps even nested. 

could use ul, li, 

or could use HTML5 `section` tags inside `article`.
and then `h3` for title of section.
This way when selecting from dom all words in span, no risk of seelcting the paper edit outline components.

but also it would make it easier to move  whole sections about as they contain words.

whole it would need is a method to add section, 
add title to it.
and remove sections.
<!-- maybe you drag from a box at the top in between the span words you want and it adds the section there. then you select the words you want to add in there etc..


TODO: learn about drag and drop properly -->

### PaperEdit Video preview
<!-- probably mroe appropriate for the rendering section, 
but since it needs the paper edit manipulation first, as well as method to unify contiguos words into segments, then decided to put it here -->
using popcorn js, transforming papercuts into sequence that meets [popcornjs sequence specification](http://popcornjs.org/popcorn-docs/modules/#sequence).

```json
     var sequence = Popcorn.sequence(       "container-id",
       [
         {
           src: "assets/snowdriving.ogv",
           in: 0,
           out: 5
         },
         {
           src: "assets/snowdriving.ogv",
           in: 7,
           out: 10
         },
         {
           src: "assets/snowdriving.ogv",
           in: 3,
           out: 6
         }
     ]);
```
which is essentially an array of segments objects. 
where each segment object as a timecode in as `in` a timecode out as `out` and a `src` as the url to the source file of the video.

TODO: veryfiry if the time is in seconds

a method needs to exist to take word level paper cut, and merge contiguos words 
<!-- (it would do so by looking at transcription id and word id. 
if for two consecutive words transcription id is the same and word id of first is word id of second +1 then they are consecutive. text is merged, 
first word tc in is kept, last word tc out is kept) -->
this will be used for preview as well as for exporting EDL and for editing the video.


[Video sequence play demo](http://jsfiddle.net/pietrops/0adkfke9/)