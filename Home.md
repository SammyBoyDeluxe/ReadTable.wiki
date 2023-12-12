# Welcome to the ReadTable wiki!


## What is ReadTable?

It´s formally a school assignment where we were tasked to read values from a CSV,JSON and XML-file and then populate a table with the headers and values specified in the file.

It consists of an (abstract) FileReader with 1 public(static readFile(String pathName)), 3 private, static methods(readCSV, readJSON, readXML). The reasoning behind this structure is that you never need an actual **FileReader**, you need what a FileReader does, as such an abstract file-reader with static methods seemed the most logical.

Any constructive feedback is welcome!