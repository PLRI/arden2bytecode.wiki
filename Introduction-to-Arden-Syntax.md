This wiki page covers some of the features of Arden Syntax. If you want to know more, you might be interested in a [paper](http://www.sciencedirect.com/science/article/pii/0010482594900027) introducing [Arden Syntax](http://en.wikipedia.org/wiki/Arden_syntax) written by George Hripcsak.

## Sample Medical Logic Module (MLM)

	maintenance:
	  title: Height check;;
	  mlmname: height_check;;
	  arden: Version 2.1;;  version: 1.02;;
	  institution: Technical University Brunswick;;
	  author: Hannes Flicka (h.flicka@tu-bs.de);;
	  date: 2011-09-20;;
	  validation: testing;;

	library:
	  purpose: check how tall a person is;;
	  explanation: As an example for reading data and writing a message;;
	  keywords: height; categorization;;
	  citations: ;;

	knowledge:
	  type: data-driven;;

	  data:
		/* read the blood pressure */
		height := read last
		  {SELECT blood_pressure FROM patient_data}; /* this is specific to your runtime environment */
		/* If the height is larger than height_treshold, output a message */
		height_treshold := 180; 
		queue_dest := destination
		  {'queue', 'name'="STDOUT"};
	  ;;

	  evoke: null_event;;

	  logic:
		if (height is not number) then
			conclude false;
		endif;
		if (height >= height_threshold) then
			conclude true;
		else
			conclude false;
		endif;
	  ;;

	  action:
		write "You're quite a tall person"
		  at queue_dest;
	  ;;

	end:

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
