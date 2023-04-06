AndBible (since version 4.1+, alpha builds starting from alpha-684) supports the following URL schema: https://andbible.org/bible/OSISREF where OSISREF is standard OSIS reference to a bible verse, such as `Gen.1.1`. See book abbreviation list [here, pages 123-124](https://www.crosswire.org/osis/OSIS%202.1.1%20User%20Manual%2006March2006.pdf).

You can also use the following query parameters:
 - `document`: to open link (by default) in a specified document (if installed).
 - `v11n`: to tell AndBible that link is given in a specific versification.

Examples:
 - https://andbible.org/bible/1Sam.1.2?document=FinRK&v11n=KJV 
 - https://andbible.org/bible/1Sam.1.2?document=FinRK
 - https://andbible.org/bible/1Sam.1.2?v11n=KJV - 

Enable feature via App Preferences > Open Bible links in AndBible.