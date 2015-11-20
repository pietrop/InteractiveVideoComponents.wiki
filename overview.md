# overview.md

## 0.components [system dependencies](./00_components_system_dependencies)
Describes the system dependencies needed for some of the components such as how to install ffmpeg with ease using brew.

## 1.components [structure](./01_components_structure)

Anything that is infrastructure, architecture related.
That interacts with node, express, ejs, stack.

## 2.components [processing](./02_components_processing)

Components concerned with the processing of the video at input stage. 
such as to generate transcriptions(srt file) using speech to text API.

and the structure of Hypertranscript json data structure generated from the parsing of the srt file.

- Video metadata *reader*
- Speech to text SDK
- Hypertranscript data structure 

## 3.component [render](./03_components_render)

Mostly client side javascript, divided into components to render the hypertranscript json data structure as html onto the page using ejs.

## 4.components [manipulate](./04_components_manipulate)

These are a mix of components that where originally from [autoEdit](http://pietropassarelli.com/autoEdit.html) and [quickQuote](https://github.com/pietrop/quickQuoteNode) and were abstracted to be more application independent. 
mostly concerned with manpipulating/working with hypertranscripts on the client side. 
(ie quote selection with quickQuote and drag and drop with autoEdit)

## 5.components [export](./05_components_export)

Agains mostly from [autoEdit](http://pietropassarelli.com/autoEdit.html) and [quickQuote](https://github.com/pietrop/quickQuoteNode), 
a collection of components a round editing video with a given set of instruciton, exporting EDL, connecting to twitter video API etc..





