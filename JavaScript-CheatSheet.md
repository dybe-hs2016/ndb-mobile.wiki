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
	* sequences of characters, spaces and numbers surrounded by " "
	* useful as labels, names, and content for your programs
* Substrings
	* Part of a String. eg: firs 50 characters of a message.
	* "string".substring(x, y); WHERE x = fist character index; y = last character index (starting index at 0).

* Booleans
	* booleans can be either 'true' or 'false'
	* compare numbers : < / > /  ==== / !== / <= / >=

* Comparison
	* console.log("Goody Donaldson".length  > 8); -> 'true'
	* console.log(8*2  === 16); -> 'true'

* Variables
	* Store values
	* Case sensitive name
	* Call by typing the variables Name
	* Overrite with new value of itsselfe varName = varName*x	
	* var varName = data;
		* sugar: varName = data;
	* data = 32 -> data type is a Number
	* data = "string/32" -> data type is String
	* data = true -> data type is Booleans
	* 

* if - else
	* if (condition)  
		{  
		 answer;  
		}  
	else   
		{  
		 answer when if returns false;  
		}  
		-> will return 'true' or 'false'  


	* if (prompt("multiply seven by nine") === "42")  
		{  
			console.log("The condition is true");  
		}  

	  else  
	  	{  
	  		console.log("The condition is false");  
	  	}

* Functions

	* A function takes in inputs, does something with them, and produces an output.

	* Declare a Function by giving it a Name with the var command followd by the keyword FUNCTION.

	* The name should begin with a lowercase letter and the convention is to use lowerCamelCase where each word (except the first) begins with a capital letter.

	* Form:
		* var functionName = function(INPUT) {  
			PARAMETER;  
		  };
        * code exampel
                * `var= function (INPUT) {  
                        PARAMETER;  
                   };`  

	* Call Function:
		* function(INPUTvalue);

	* Example:
		* DEFINE FUNCTION: var greeting = function (name) {  
		    console.log("Great to see you," + " " + name);  
		  };  

		* CALL: greeting(emely);

		* OUTPUT: Great to see you, emely
		




## Codecademy Section I Getting Started
|  code  |  description  |
|---|---|
|  "string".length  |  counts length of string  | <!-- also echoes it? -->
|  1 + 93 - 45 * 8.3838 / 93.03 |  calculate  |
|  //  |  comments  |
|  confirm('text')  |  opens pop-up dialogue box with 'text' and buttons 'ok' 'cancel'. clicking ok returns 'true', cancel returns 'false'  |
|  prompt('text')  |  opens prompt with text. the entered prompt is returned as "string" / "12+13"  |
|  console.log()  |  will take whatever is inside the parentheses and log it to the console below your code. commonly called printing out  |
|  % [modulo]  |  prints the remainder of the devision of two numbers eg: 23%10 = 2 with reminder 3  |
|    |    |
|    |    |


* Last Exercise from Section I

	var name = prompt ('enter your name');
	var finished = ("I finished my first course!");

	if (confirm ("is your name: "+name+"?") === true)  
	    {console.log ("you did it right but hit cancel the next time!");  
	    }  
	else  
	{console.log (finished);  
	};  

## Codecademy Section II Functoins

|  code  |  description  |
|---|---|
|  "string".length  |  counts length of string  |

# Resources
* [Codecadamy JavaScript Glossary] (https://www.codecademy.com/articles/glossary-javascript)

# Further Resources
* [Mozilla Developer Network (MDN)] (https://developer.mozilla.org/en-US/docs/Web/JavaScript)
