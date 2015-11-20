# components render
Mostly client side javascript, divided into components to render the hypertranscript json data structure as html onto the page using ejs.
<!--  (or osme other handlebars templating system?)
 -->

And in client side javascript for interactivity with the hypertranscript.

Ideally separating backend and front end with an API.
These client side components can take the specified json and render the page.

## render
given a hypertranscript json, with ejs as described in components processing section, using ejs it can be rendered with the following code.

```html
<!-- hypertranscript.ejs to render hypertranscript span tags iterating over hypertranscript's json object -->
<div class="transcriptionContainer">
<article class="transcription">
	<!-- use <section> for different speakers if  -->
	<p class="line">
	<% for(var i=0; i < hypertranscript.words.length; i++ ){ %>
		<% var word = hypertranscript.words[i]; %>
		<span class="transcriptWords" id=<%= word.id %> startTime=<%= word.startTime %> endTime=<%= word.endTime %> ><%= word.text %></span>
			<% if (word.text.indexOf(".")!= -1){ %>
				<!-- if punctuation is present then closes p tag -->
				</p><p>
			<% } %>
		<% }%>
</article>
</div> <!-- transcriptionContainer -->
<!-- transcript interactivity -->
```

When the word contains a `.` then `p` tag is closed to divide words into paragraphs.

and it renders as

```html
<div class="transcriptionContainer">
<article class="transcription">
	<!-- use <section> for different speakers if speaker diarization present -->
	<p class="line">
		<span class="transcriptWords" id="0" starttime="0.93" endtime="2.25">you</span>
		<span class="transcriptWords" id="1" starttime="1.37" endtime="4.88">wouldn't</span>
		<span class="transcriptWords" id="2" starttime="1.81" endtime="3.56">even</span>
		<span class="transcriptWords" id="3" starttime="2.25" endtime="3.12">be</span>
		<span class="transcriptWords" id="4" starttime="2.68" endtime="5.75">talking</span>
		<span class="transcriptWords" id="5" starttime="3.12" endtime="5.32">about</span>
		...
```

TODO: extra logic should be added so that if the hypertranscript contains a speaker diarization section then paragraphs should be included in HTML5 `<section>` tags. with a id to identify each speaker.
This way in CSS there can be some color coding of the speakers.

see example of how spoken data shows speaker diarization by changing background color of text.
![spoken data example](http://cdn0.capterra-static.com/screenshots/2096807/7187.png)

(in this example is all gree background as there is only one speaker).

## client side js interactivity

and hypertranscript needs to be 

- clickable
- searchable
- scroll sync
- word hilight while playing

**clickable**: you click on the word and takes you to the corresponding part of the video.   

**searchable**: should be possible to search the text with ease.    

**scroll sync**: the text area should scroll as the video playes, keeping current corresponding text visibele.    

**word hilight while playing**: words should change color to show current word been spoken       

TODO: Some of these have been done using JQuery and althou working 
there is a need for refactoring, to simplify the code, and remove jquery while mantaining cross browser compatibility.

Also trying to refactor so that they are contained in a function that takes in the id of the video element and the transcript element (or other elements working with) in order to abstract from the specific html.

see `hypertranscript_interactivity.ejs` for implementation details. 
along side with `hypertranscript_show.ejs`

<!-- ### clickable


### searchable


### scroll sync



### word hilight while playing -->




