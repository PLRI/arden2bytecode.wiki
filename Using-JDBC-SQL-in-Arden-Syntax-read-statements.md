Arden2ByteCode supports usage of JDBC drivers in order to connect to external data sources. If properly set up, SQL statements can be issued in read statements.  
Let's have a look at an example:

	maintenance:
	
	  title:  SQL example;;
	  mlmname:  sql_example;;
	  arden:  Version 2.1;;  version:  1.70;;
	  institution:  arden2bytecode authors;;
	  author:  Hannes Flicka;;
	  specialist:  ;;
	  date:  2011-09-08;;
	  validation:  testing;;
	
	library:
	
	  purpose:  demonstration of arden syntax;;
	  explanation:  ;;
	  keywords:  hello world;;
	  citations:  ;;
	
	knowledge:
	
	  type:  data-driven;;
	
	  data:
		 stdout_dest := destination
		  {STDOUT};
		 temperature := read last 3 from {select temperature from person where person.name='A' order by timestamp asc};
		 temperature_average := average temperature;
	     ;;
	
	  evoke:
	      null_event;; 
	      
	  logic:
	      conclude true;;
	
	  action:
	     write "The last 3 measured temperature values were: " || temperature at stdout_dest;
	     write "The average temperature of the last 3 values is: " || temperature_average
	     at stdout_dest;;
	
	  urgency:  50;;
	
	end:

The above MLM reads the last 3 temperature values for person 'A' from the database and computes their average.  
It is assumed that the database is created as follows:

	create table person (name string, temperature real, timestamp string)

