This wiki page covers some of the features of Arden Syntax. If you want to know more, you might be interested in a [paper](http://www.sciencedirect.com/science/article/pii/0010482594900027) introducing [Arden Syntax](http://en.wikipedia.org/wiki/Arden_syntax) written by George Hripcsak.

## Sample Medical Logic Module (MLM)

	...to be written...

## Medical Logic Module (MLM) Structure

A Medical Logic Module consists of three parts or categories, namely _maintenance_, _library_ and _knowledge_.  
These categories are marked with their corresponding names and a colon.  
The categories make up the top level of the MLM structure as presented in the following (incomplete) MLM:

	maintenance:
	  /* maintenance slots appear here */
	
	library:
	  /* here goes the library metadata */
	
	knowledge:
	  /* actual program logic goes here */

### Maintenance category

The maintenance category contains general metadata about the MLM such as author, date of creation, title, etc.
