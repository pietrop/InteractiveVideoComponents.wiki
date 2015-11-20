# components export


## Paperedit -> json
We've discussed in components manipulate section paper edit preview how a method needs to exist to take word level paper cut, and merge contiguos words.

it would do so by looking at transcription id and word id. 
if for two consecutive words transcription id is the same and word id of first is word id of second +1 then they are consecutive. text is merged, 
first word tc in is kept, last word tc out is kept.

this will be used for:
- preview paperedit
- exporting EDL
- editing the video.
- exporting plain text version of paper edit*

*althou for exporting plain text version of paper edit it might be better to have a paper edit.json that contains also outline elements, such as headings and sections when present.

```ruby
def join_consecutive_segments
	sequenceArray = []
	sq = self.return_sequence
	sq.each do |item|
		new_segment ={}
		new_segment['tcin']=item.first['tcin']
		new_segment['tcout']=item.last['tcout']
		words =[]
		item.each do |w|
			words<< w['word']
		end 
		new_segment['word']=words.join(" ")
		new_segment['transcriptionid'] =item.first['transcriptionid']
		new_segment['transcriptionsrc'] =item.first['transcriptionsrc'].to_s
	sequenceArray<< new_segment
	end 
	return sequenceArray
end 
```

<!-- second part of method 
method return_sequence is not implemented properly as it uses line id rather then word id to check if words are contiguos-->

However there should be both a method as described above for export porpuses with contiguos words merged.

But the internal state of the paper edit should be kept but a paper edit json where the granularity is at word level.
to facilitate manipulation (drag and drop) of single or multiple words / papercuts a round the paper edit. 


## Paperedit -> edl
Takes in a json, and returns an EDL.

this was initialy done using ruby erb

```ruby
<%  n =0 %>
<%= "TITLE: #{@paperedit.projectname.upcase}
FCM: NON-DROP FRAME" %>

<% rec_in = Timecode.parse("00:00:00:00",fps = 25) %>
 <% @paperedit.lines.order("position asc").each do |l| %>
 <% tc_meta = Timecode.parse(l.transcript.tc_meta, fps = 25) %>
 <% time_in = Timecode.parse_with_fractional_seconds(l.tc_in, fps = 25) %>
<% time_out = Timecode.parse_with_fractional_seconds(l.tc_out, fps = 25) %>
 <% rec_out =  time_out - time_in + rec_in%>
<%  n += 1 %>
<% reel = l.transcript.reel.gsub(/_/,"") %>
<%= <<-PARAGRAPH
00#{n}  #{reel[0..7]} AA/V  C        #{time_in + tc_meta} #{time_out + tc_meta} #{rec_in} #{rec_out}
* FROM CLIP NAME:  #{l.transcript.filename.upcase}
* COMMENT:#{" "}
FINAL CUT PRO REEL: #{l.transcript.reel} REPLACED BY: #{reel[0..7]}
  PARAGRAPH
  %>
  <% rec_in = rec_out%>
<% end %>
```

then refactored into model side method

```ruby
def print_as_edl
result =[]	
n =0 
result<<"TITLE: #{self.name.upcase}"
result<<"FCM: NON-DROP FRAME" 
rec_in = Timecode.parse("00:00:00:00",fps = 25) 
sequence = self.return_sequence

sequence.each_with_index do |line, index| 
	fir_indx = 0
	last_indx=(line.size) - 1	
	transcription = Transcription.find(line[fir_indx]['transcriptionid'])
	tcin = line[fir_indx]['tcin']
	tcout=line[last_indx]['tcout']
	tc_meta = Timecode.parse(transcription.tc_meta, fps = 25) 
	time_in = Timecode.from_seconds(tcin, fps = 25) 
	time_out = Timecode.from_seconds(tcout, fps = 25) 
	rec_out =  time_out - time_in + rec_in
	n += 1 
	reel =transcription.reel.gsub(/_/,"") 

result<< <<-PARAGRAPH
00#{n}  #{reel[0..7]} AA/V  C        #{time_in + tc_meta} #{time_out + tc_meta} #{rec_in} #{rec_out}
* FROM CLIP NAME:  #{transcription.filename.upcase}
* COMMENT:#{" "}
FINAL CUT PRO REEL: #{transcription.reel} REPLACED BY: #{reel[0..7]}
  PARAGRAPH
	rec_in = rec_out
end#loop

return result.join("\n") 

end#edl
```


edl is plain text and looks like as an example 

```
TITLE: T
FCM: NON-DROP FRAME
001  NO NAME AA/V  C        00:00:00:02 00:00:00:09 00:00:00:00 00:00:00:07
* FROM CLIP NAME:  CLIP15.MOV
* COMMENT: 
FINAL CUT PRO REEL: NO NAME REPLACED BY: NO NAME

002  NO NAME AA/V  C        00:00:00:11 00:00:04:06 00:00:00:07 00:00:04:02
* FROM CLIP NAME:  CLIP15.MOV
* COMMENT: 
FINAL CUT PRO REEL: NO NAME REPLACED BY: NO NAME

003  NO NAME AA/V  C        00:00:03:20 00:00:06:05 00:00:04:02 00:00:06:12
* FROM CLIP NAME:  CLIP15.MOV
* COMMENT: 
FINAL CUT PRO REEL: NO NAME REPLACED BY: NO NAME
```

where `NO NAME` is the default name of the card in the video camera

explained as 

![EDL explained](notes_img/EDL.png)    

[more on EDL from apple documentation](https://documentation.apple.com/en/finalcutpro/usermanual/index.html#chapter=96%26section=1%26tasks=true)

[EDL maxguide](http://www.edlmax.com/EdlMaxHelp/Edl/maxguide.html)

also interesting [What is timecode](http://www.edithouse.com.au/information/about_timecode.html)

TODO: refactore in node

## Paperedit -> plain text

For sharing and preview porpouses a method to export the paper edit sequence to plain text with timecodes could be usefull.

```ruby
def print_as_text
	n =0 
	result =[]		  
	result << "Paper Edit: #{self.name} "
	result << "by: #!{@user.email} "
	result << "Time: #{Time.now.strftime("%Y-%m-%d_%R")}"

	@transcriptArray =[] 
	self.hyperpaperedit.each do |l| 
		@transcriptArray << l['transcriptionid'] 
	end 
	m=0
	n=0
	result <<"Transcripts used in this Paper Edit:"
	@transcriptArray.uniq.each do |t| 
		result << "Transcript #{n+=1}:  #{Transcription.find(t).name} , File name: #{Transcription.find(t).filename}"
	end 
	result << "\n"
	rec_in = Timecode.parse("00:00:00:00",fps = 25) 

sequence = self.return_sequence

	sequence.each_with_index do |line, index| 
	# line.each_with_index do |l, index| 
		fir_indx = 0
		last_indx=(line.size) - 1
		# result<<sequence.inspect
		transcription = Transcription.find(line[fir_indx]['transcriptionid'])
		tcin = line[fir_indx]['tcin']
		tcout=line[last_indx]['tcout']
		tc_meta = Timecode.parse(transcription.tc_meta, fps = 25) 
		time_in = Timecode.from_seconds(tcin, fps = 25) 
		time_out = Timecode.from_seconds(tcout, fps = 25) 
		words =[]
		line.each do |w|
			words<<w['word']
		end 
		rec_out =  time_out - time_in + rec_in
		m += 1
		reel = transcription.reel.gsub(/_/,"") 
result << <<-PARAGRAPH
 #{m}  #{time_in } #{time_out } : #{words.join("")}
From transcript: #{transcription.name}
PARAGRAPH
		# result << "tcin"
		# result << tcin
		# result<<"tcout"
		# result<< tcout
	# end #loop

end #loop line
 result << <<-PARAGRAPH
*Timecode reference relative to transcription file
beta.autoedit.io
PARAGRAPH

	return result.join("\n") 

end#to txt method

```

however as mentioned above *althou for exporting plain text version of paper edit it might be better to have a paper edit.json that contains also outline elements, such as headings and sections when present.

## paperedit -> video
Module that takes in a json on contiguos segments.

default HTML5 mp4. but should take argument with format options
- HTML5 mp4
- HTML5 ogg
- HTML5 webm
- Apple ProRes LQ
- Apple ProRes HQ

Uses ffmpeg to:

- Trim the segments
- Concat the segments

TODO: Try [node-fluent-ffmpeg](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg)    


Another thing to look into is video streams, headless.
apparently it's much faster to move bits about, and could lead to faster rendering/exporting.

## Trim video 
Trim video given, src of video file, timecode in and duration.

mostly to use with Twitter Video API - quickQuote
in twitter video api context should use [twitter video specs](https://dev.twitter.com/rest/public/uploading-media) with [node-fluent-ffmpeg](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg)

example implementation

```json
var ffmpeg = require('fluent-ffmpeg');
var command = ffmpeg();

var trim_video = function(src,input,duration){
	var videoSrc= src;
	var input = input;//sec
	var duration = duration; //sec
	var output = videoSrc.split(".")[0] + ".mp4";//html5
	var command = ffmpeg(videoSrc).seekInput(input).setDuration(duration).output('output.mp4').videoCodec('libx264').size('1280x1024').aspect('3:1').on('end', function() {
	    console.log('Finished processing');
	  })
	  .run();


}
//could also use `.audioCodec('libfaac')` but needs to be installed on system

// example of use 
trim_video('debate_test.mp4',773,3.40);
```

This could be integrated in `paperedit -> video` component, 
after all this is the base case for it.
but would need to pass it param with specs ie
- twitter video specs
- html5 - mp4
- html5 -ogg
- html5 -webm
- Apple Pro Res LT
- - Apple Pro Res HQ


## draw text on video Over impose subtitles text on video - Twitter Video API - quickQuote
Videos on twitter, start without sound. 
it be good to "burn" the text of the corresponding subtitles on the video, so that viewers can see the video and get an incentive to turn the audio on.
or if they do not wish to turn the audio on, they still get the gist of what has been said in the video.

TODO: look into wrapper for image magic.

also look into handbrake wraper.
or see if ffmpeg can do this.

[handbrake and subtitles](http://www.makeuseof.com/tag/how-to-use-handbrake-to-attach-subtitles-to-a-movie-file/)

[some int in this issue here about using video filter in node-fluent-ffmpeg](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/issues/374)

However this needs the 'drawtext' filter installed in ffmpeg. <!-- dependency -->
[Draw text](http://ffmpeg.org/ffmpeg-filters.html#drawtext-1)

if ffmpeg already installed

```
brew reinstall ffmpeg --enable-libfreetype --enable-libfontconfig --enable-libfribidi --enable-drawtext
```

<!-- --enable-filter=drawtext ? -->

nice option could be to use 

```
drawtext="fontsize=15:fontfile=FreeSerif.ttf:text=LONG_LINE:y=h-line_h:x=-50*t"
````
which according to [the documentation](http://ffmpeg.org/ffmpeg-filters.html#drawtext-1)

>Show a text line sliding from right to left in the last row of the video frame. The file LONG_LINE is assumed to contain a single line with no newlines.

## Twitter Video API - quickQuote
export to twitter video api.
Modules takes in a json and export to twitter api

json example of video tweet:

```json
{
	videosrc: "",
	status:""
}
```

TODO: figure out the following 

perhaps it also needs some user autenticaiton tokens?

maybe using [passportjs](http://passportjs.org)?

it could return a url to the tweet?

## Youtube Video API 
export video to youtube, with optional description text
and privacy listing: public, unlisted, private.
unlisted as default.

## Facebook Video API 
Similar to twitter and youtube one.


## Export Custom Xmls
<!-- Adobe Premiere Pro -->
<!-- Avid-->

TODO: Something to look into as EDL might not be widely supported long run.


could use [json to xml](https://github.com/soldair/node-jsontoxml) library to export from json sq to xml premiere(?)/Avid...