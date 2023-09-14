# Deep linking / Bible links

AndBible (since version 5.0+, alpha builds starting from alpha-684) supports the following URL schema: https://read.andbible.org/OSISREF where OSISREF is standard OSIS reference to a bible verse, such as `Gen.1.1`. See book abbreviation list [here, pages 123-124](https://www.crosswire.org/osis/OSIS%202.1.1%20User%20Manual%2006March2006.pdf).

You can also use the following query parameters:
 - `document`: to open link (by default) in a specified document (if installed).
 - `v11n`: to tell AndBible that link is given in a specific versification.

AndBible allows copying link of current page via Window button menu -> Copy link to clipboard. 

## Alternative (Only in non-google builds)

We also support StepBible.org links in the following format

 - https://stepbible.org?q=reference=REF|version=FinRK&v11n=KJV

"v11n" is not supported by StepBible but you can use it if you target AndBible.
"version" (document) is supported by StepBible IF their version name is the same as our document name.

And bible.com:

 - https://www.bible.com/fi/bible/1745/1SA.13.FINRK

## Examples

 - https://read.andbible.org/1Sam.1.2?document=FinRK&v11n=KJV 
 - https://read.andbible.org/1Sam.1.2?document=FinRK
 - https://read.andbible.org/1Sam.1.2?v11n=KJV 
 - https://read.andbible.org/1Sam.1.2-1Sam1.5?v11n=KJV 
 - https://stepbible.org?q=reference=Gen.1.1
 - https://stepbible.org?q=reference=Gen.1.1&document=FinRK&v11n=KJV


## Enabling feature

Enable feature via App Preferences > Open Bible links in AndBible.