Ian Watt writes:

## Challenge

As far as I am aware there is no single, open data source of information on jazz musicians.

Due to years of work by a Canadian acquaintance of mine I now have an 179-pge MS Word document with about about 8000 jazz musicians details. 

For each musician I have
- Month and Day of birth
- Year of birth
- Possible alternative birth date
- Names
- Instruments played
- Date of death / alternative death date

When he used Word he wasn't thinking about data formats.

As these are all in a word doc and the formatting, use of brackets, capitalisation, date formats etc is inconsistent extracting meaning is a challenge for non-human readers.

#Opportunity
I've had some success using Python in extracting some of the data and putting it into a structure but have some work to do yet.

My aim is to 

- get it all into a highly structured format then,
-  feed that into a Data Base, then to create 2 things
 - a web-based admin interface to update it, correct errors, 
 - and a web-based query front end.

It would be fun (in my view) to be able to ask the system 
- What was the average lifespan of someone who played alto saxophonist? 
- How much older I am now than Lester Young was when he died etc

#More
Future enhancements could be to link the entries to a discography for each (http://www.jazzdisco.org/ ) to match dates with notable recording, to add non-jazz musicians to a separate category (just so long as there is no C&W category).

Using it as open data store - and planning in an API from the start would mean that someone could build extra functionality onto it (e.g. a Twitter account that tweets which musicians were born on this date, notable anniversaries - eg on 6 Dec 1920 that it is Dave Brubeck's centenary).
