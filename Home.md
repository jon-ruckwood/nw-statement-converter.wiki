# Introduction 
The outcome of this project is to make importing Nationwide statements into iBank a relatively painless experience. To this end I hope to create a Mac application that will allow multiple statements to be dropped onto it, each statement will then be converted to a format that iBank's import feature can handle.

## The Conversion Process
Currently when you download Nationwide statements they are in the following format:

|*Date*          |*Transactions*  |*Credits*|*Debits*|*Balance*|
|----------------|----------------|---------|--------|---------|
|01 January 2007 |"Pay card"      |         |"£10.00"|"£90.00" |
|02 January 2007 |"Pay card"      |         |"£10.00"|"£80.00" |
|03 January 2007 |"Transfer"      |         |"£10.00"|"£70.00" |
|04 January 2007 |"Cheque Credit" |"£30.00" |        |"£100.00"|

The application will take this format and convert it into:

|*Date*     |*Memo*          |*Amount* |
|-----------|----------------|---------|
|2007/01/01 |"Pay card"      |"£-10.00"|
|2007/01/02 |"Pay card"      |"£-10.00"|
|2007/01/03 |"Transfer"      |"£-10.00"|
|2007/01/04 |"Cheque Credit" |"£30.00" |

This is saved in a new statement file and then it can be imported into iBank.

# Instructions

This program will converter Nationwide CSV statement files into a format that will work with iBank's import feature. To operate simply select one or more CSV files and drag them onto the Nationwide Statement Converter program. 

This opens a new window and shows you the details of the conversion progress. Any errors or problems will be displayed in this window. Your converted statements will be saved in same the location as the statements you dropped onto the program.

The conversion process will turn transactions in the statement from: 
```csv
Date, Transactions, Credits, Debits, Balance
08 December 2006,"Pay card",,"L27.54","L2933.54"
11 December 2006,"Pay card",,"L220.00","L2713.54"
11 December 2006,"Transfer",,"L30.00","L2683.54"
```
To:
```csv
Date, Payee, Memo, Amount
2006/12/8,,"Pay card","L-27.54"
2006/12/11,,"Pay card","L-220.00"
2006/12/11,,"Transfer","L-30.00"
```

Once you have converted your statements load up iBank's Import Screen. For iBank to import the converted statements correctly you need to ensure that the column order matches the following:

    Date, Payee, Memo, Amount

And that the Date Format drop down is set to:

    yyyy/mm/dd

These steps should ensure iBank imports the data correctly.

# Releases
* 1.0.2
 - Fixed [Defect #2](http://code.google.com/p/nw-statement-converter/issues/detail?id=2) - Changed the converter to handle the new statement CSV format.
* 1.0.1
 - Minor release with improved documentation, no functional enhancements
* 1.0
 - Initial release to get it out the door