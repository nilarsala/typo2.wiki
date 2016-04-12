The sample code for typography serves as a tutorial for using Google fonts in a web page. As research shows, sites were coded with the eleven "web-safe" fonts for  compatibility. This resulted in web pages that looked alike and typography that had to stay within certain parameters. @Font-face soon emerged to allow allow web developers and designers to use outside fonts not used as core web fonts by allowing @fontface to be used in CSS which could link font codes located in the files for the page.


Sample code: 

@font-face { /* declare fonts */
	font-family: "MuseoLight";
	src: url("fonts/Museo300-Regular.eot");
	src: local("Museo 300"), local("Museo-300"),
		url("fonts/Museo300-Regular.woff") format("woff"),
		url("fonts/Museo300-Regular.otf") format("opentype"),
		url("fonts/Museo300-Regular.svg#Museo-300") format("svg");
		}
		/* display fonts */
		h1 { font: 24px/1 MuseoLight, Verdana, sans-serif; }
		h2 { font: 18px/1 MuseoLight, Verdana, sans-serif; }
		h3 { font: 14px/1 MuseoLight, Verdana, sans-serif; }




Not all browsers use the same file format which lead to site problems. Standard coding was made to allow coders to add additional supporting code which would allow the best use file format for the browser.

Later, companies like Google and TypeKit added webfont services that host fonts publicly and allow coders to bypass many dilemmas found in font formatting.

This code is a tutorial to add Google fonts to htlm and css code for cross browser compatibility. 

