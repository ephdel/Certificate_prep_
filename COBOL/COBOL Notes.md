

Related programming languages to be aware of and learn

JCL


# 
Common Business Oriented Language

VS COBOL II is a common/popular version

COBOL/370 includes more features and object oriented features

Enterprise COBOL for Z/OS


COBOL is an english-like computer language to make it more readable, more understandable, and pretty transparant about what it's trying to do

# Structure of COBOL programs

- Division
- Section
- Paragraph
- Sentence
- Statement
- Clause/verb
- Character/word

## Divisions 

Identification Division
	identifies name of program, programmer, date compiled, and security level, how the program should be used

Environment division 
	Machine related details like the environment required to run the program, and the and the mapping between the files on the system into the program

Data division
	file section
	working section
	report section
	What type of storage or memory


Procedure division
	business logic of program
	Where all the sections and paragraphs go
	how to set up variables
	interacting with the user
	etc



All divisions must end with a .


## Sections

Must begin with AREA A

``` Example_1
MAIN-PARA.
	MOVE "HELLO WORLD" TO WS-HELLO.
	MOVE A TO B
	MOVE C TO D
	COMPUTE E = C + D.
	DISPLAY WS-HELLO.
	STOP RUN.
```

This is one sentence. Sentences can be broken down into multiple statements across multiple lines but must end in a .
```
	MOVE A TO B
	MOVE C TO D
	COMPUTE E = C + D.
```

In this example `MOVE A TO B` is one statement

#revisit_this Section 1 videos 3+4

https://www.udemy.com/course/mainframe-the-complete-cobol-course-from-beginner-to-expert/learn/lecture/9781700


## Coding rules in COBOL

[https://www.udemy.com/course/mainframe-the-complete-cobol-course-from-beginner-to-expert/learn/lecture/9781700|Link to 1.5]



Column 1-6 is the Sequence Number Area, reserved for sequence numbers
	Sometimes blank, sometimes provides context to a series of statements

Column 7 is the Indicator area - used for comments, continuation, "D"
	multipurpose area to indicate a continuation of a line or a debugging area

Column 8-11, Area A
	Area where divisions, sections, paragraphs, are defined
	Start and end of any division, paragraph, section should be here
	
	Technically, this can be coded anywhere between 8 and 11
	




Column 12-72 - Area B
	Contains statements, sentances, clauses, characters
	

73-80 are for program identification

## DIVISIONS in COBOL


COBOL has a hierarchy structure

Statements are a single directive usually starting with reserved words, a COBOL sentence can contain multiple statements

The "." Indidicates that all prior statementsthat have not yet ended are now declared terminated

explicit scope terminator

```COBOL_Example_2
IF ITEM = "B"
	ADD 2 TO TOTAL
END-IF
```

In this example the "END-IF" means not needing the period because the termination point is implicit


paragraphs are user defined written by you to give the program structure, and usually paragraphs represent a specific action often broken up by smaller steps

In this way, you can call a paragraph later in the same way that you can call a function in other programming languages

Paragraphs are nested into sections, with user or pre-defined names to give the program structure



![[COBOL_1.6.3.png|400]]







![[COBOL_1.6.1.png|900]]


A statement is a single directive like add/ divide/ move / compute

```Statement_Example_1
ADD 2 TO TOTAL.
```

COBOL Variables

Every programming language has some sort or variation of variables

COBOL has its own spin on some of the details and nuances

COBOL calls them data name can be anything 30 char or less, has no spaces, letters, spaces, or hashes, and isn't a reserved word

Examples:

`BALANCE
`INVENTORY12345`
`NORTHAMERICANSALESIN2020-FINAL`

Examples of non-functioning data names/variables

`top-5-%`
`SALES INFO`

Picture (Pic) Clause
sets data type of programmer selected name

Lots of types of PIC clauses, where the following character indicates what the clause holds

	PIC 9 where the 9 indicates the variable is numeric in nature

		PIC 9(4) numeric variable and there are 4 digits in the variable

	PIC A means single alphabetic character. since no length is specified, there's only one char

	PIC X(8) allows for 8 alphanumeric characters


V in a PIC clause indicates decimal position

PIC 9(4)V99 could read out as a cost or date code like 1234.56

Literals contain data that doesn't change over the course of the program, and is a more fixed/independent variable, like the name of a company or copyright information. Anything that needs to stay fixed while the program rums


Literals help make COBOL more efficient and should be used when possible and where it makes sense


All of the data used gets set up in the Data division using a Data relationship

![[COBOL_1.6.4.png]]

Level indicators have a descriptive entry
PRINT-REC has the 01 level indicator
ACCT-NO-O has it's level indicator below and tabbed over

![[COBOL_1.6.5.png|750]]

In this example, we can see WHO, WHERE, and WHY get assigned values in the procedure division, and then HOURS gets assigned a value of 19 and RATE is set to 23


The following compute section uses the variables to calculate the gross-pay

```COBOL_Example
COMPUTE GROSS-PAY = HOURS * RATE
```

This section of code will set the GROSS-PAY as a computational output of HOURS multiplied by RATE or 19 * 23




The following display section displays the values that each variable has been assigned
	NAME should display "Captain COBOL" when showing the value assigned to WHO
	LOCATION should display "San Jose, California" when showing WHERE
	REASON should show "Learn to be a COBOL expert" when showing WHY


SELECT and ASSIGN clauses in the environment division
FD statements in the data division
OPEN, CLOSE, READ INTO, and WRITE FROM

 ![[COBOL_1.6.6.png]]

File control paragraph in input/output section of environment division
associating each internal file with external data set

the select and assign 


A data set is made of records

data can be loaded as a block, where a block is a group of records


# Program Structure

COBOl relies on the concept of passing control
	the way you write your code spells out how it should run
	The structure needs to be intentional

COBOL passes control using the perform keyword and paragraphs


Don't use GO TO unless you absolutely have to and you know exactly what you're doing and why, and how GO TO works #best_practices

When planning a program, try to think in paragraphs
	A paragraph gets defined in procedure division. The declaration of a paragraph is terminated with a period, and can contain many sentences, statements, and clauses
	you really want to spend time up front charting the flow of the program to decide what part of the program is handled by what paragraph (like the reasons.md file idea)
	
	If you find yourself typing the same lines over and over again, those lines can be packaged into a paragraph
	A paragraph can come before or after the code calling it, but it's best to keep paragraphs close to the code calling them

## Examples of conditions and how they are used

Loops can be performed by using **TIMES**, like `PERFORM 10 TIMES` 
In this example, the program will perform `MOVE FIELD-A TO FIELD-B` and then `WRITE RECORD` 10 times and then stop

![[COBOL_1.6.8.png|550]]



**THRU** can be used to specify specific blocks that should run
In this example, the program will run 1000-PARAGRAPH-A first, immediately run 2000-PARAGRAPH-B and then 3000-PARAGRAPH-C, and then skip 4000-PARAGRAPH-D entirely

![[COBOL_1.6.7.png|500]]


