# Basics
## Structure
A.B();	

## Syntax
* The computer doesn't worry about extra spaces between words or brackets. It just cares about the order of where things are placed and that you have used the right characters (){}[]"";

## Data Types

* Numbers
	* all numbers [42 ; 3.14159265359]
	* you can do math with numbers : + - * / () % 

* Strings
	* sequences of characters, spaces and numers surroundet by " "
	* useful as labels, names, and content for your programs
* Substrings
	* Part of a String. eg: firs 50 characters of a message.
	* "string".substring(x, y); WHERE x = fist charakter index; y = last character index (starting index at 0).

* Booleans
	* booleans can be either 'true' or 'false'
	* compare numbers : < / > /  ==== / !== / <= / >=

* Comparison
	* console.log("Goody Donaldson".length  > 8); -> 'ture'
	* console.log(8*2  === 16); -> 'true'

* Variabes
	* Store values
	* Case sensitive name
	* Call by typing the variables Name
	* var varName = data;
	* data = 32 -> datatype is a Number
	* data = "string/32" -> datatype is String
	* data = true -> datatype is Booleans

* if - else
	* if (condition)
		{
		 answer;
		}
	else 
		{
		 answer when if returns false;
		}
		-> will return 'ture' or 'false'


	* if (prompt("multiply seven by ninie") === "42")
		{
			console.log("The condition is true");
		}

	  else
	  	{
	  		console.log("TThe condition is false");
	  	}


## Codecadamy Sectoin I
|  code  |  description  |
|---|---|
|  "string".length  |  counts length of string  | <!-- also echoes it? -->
|  1 + 93 - 45 * 8.3838 / 93.03 |  calculate  |
|  //  |  comments  |
|  confirm('text')  |  opens popup dialogue box with 'text' and buttons 'ok' 'cancel'. clicking ok returns 'ture', cancel returns 'false'  |
|  prompt('text')  |  opens promt with text. the entered prompt is returned as "string" / "12+13"  |
|  console.log()  |  will take whatever is inside the parentheses and log it to the console below your code. commonly called printing out  |
|  % [modulo]  |  prints the remainder of the devision of two numbers eg: 23%10 = 2 with reminder 3  |
|    |    |
|    |    |

# Resources
* [Codecadamy JavaScript Glossary] (https://www.codecademy.com/articles/glossary-javascript)
