This page is where we keep track of tasks to be completed. 

Dardo:
* Indentation
* sense numbers
* foreign text

Daniel:
* Markup of &lt;derivation> and &lt;septuagint>: Perhaps the best solution for this is simply to mark up both together as etymology because they both relate to the history of the word. One identifies the word's relationship to another word, and the other shows its use in another (older) corpus. See http://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-etym.html.
* script to convert Hebrew Strong's numbers into Hebrew text: It appears that when they did their work using Strong's numbers, the ones that did not come out in real Hebrew have" some kind of punctuation or whitespace inside the <ref> element. For example: "&lt;ref osisRef="H2308,">H2308,&lt;/ref>" or &lt;ref osisRef="H609]">H609]&lt;/ref>". Once these are corrected, we can apply a script to fix them. 

Still to decide on: @n vs. @lemma and @osisID vs. third option?

Items to look out for in manual editing: 
* foreign elements that are not tagged
* untagged italic text, esp. glosses