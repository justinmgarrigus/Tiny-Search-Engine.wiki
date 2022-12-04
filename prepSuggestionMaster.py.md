# Overview
prepSuggestionMaster.py is a backend function which iterates through a list of search suggestion seeds (partial searches and key phrases for indexed websites), and elaborates them through a search on a request library to create a CSV file called suggestionMaster.csv. suggestionMaster.csv is used to populate the search trie of searchSuggestion.py. The trie data structure is created with the standard trie structure implementation, but is augmented by this cached CSV.
# Execution
To execute, simply integrate with a project and run:
appendPrepSuggestionMaster() #for appending new elaborated searches to the master CSV file
OR
resetPrepSuggestionMaster() #for creating a completely new CSV file from the entire list of search suggestion seeds
Then to perform a search, and properly maintain all of the dependent data structures shown below in the second figure, create a trie data structure object called ss, then run:
listOfSuggestions = searchSuggestionDriver(searchString)
# Documentation
The creation of a readable, compatible data set of auto-suggestions accounts for the bulk of what makes the auto-suggestions usable and partially accurate.  The end-user of the search engine will not interact with prepSuggestionMaster directly, it is strictly an ancillary backend helper function. Firstly, a list of search seeds are created in a text file called suggestionSeeds.txt. There are currently 205 seeds in the text file ranging among the categories indexed by the index portion of the project. Each of those 205 seeds are elaborated by searching for them with the help of an open source HTTPs library called requests. Each seed is elaborated to a list of up to eight search suggestions and autocompletions by grabbing the argument of the search. This list of up to eight search suggestions is then stored in a larger two-dimensional list of lists. Finally, with the help of the built-in CSV library of Python, this array is written to a CSV called suggestionMaster.CSV. The CSV file of all of the autosuggestions is bulk loaded into an object of the SearhSuggestion() trie at the outset of the search engine process. A sequence diagram is given below of the setup process for the trie data structure. Two functions are used, one to only append new search suggestion elaborations to the trie structure, and another to create a new reseted CSV if something were to corrupt the CSV.
The flow of any given search suggestion elaboration goes through the searchSuggestionDriver() function which accepts a search string, and returns a list of possible autocomplete suggestions.

<img width="484" alt="Screenshot 2022-11-06 at 8 17 55 AM" src="https://user-images.githubusercontent.com/97369256/200182799-2efd4907-0ca9-4088-bf51-c678d8fea2c0.png">

<img width="357" alt="Screenshot 2022-12-03 at 4 01 02 PM" src="https://user-images.githubusercontent.com/97369256/205469215-18174877-b975-4acf-b95b-366233010b12.png">

# Testing

An empty list and an extremely large list were tested through the files "empty.txt" and "large.txt" 

[empty.txt](https://github.com/justinmgarrigus/Tiny-Search-Engine/files/9946305/empty.txt)
[large.txt](https://github.com/justinmgarrigus/Tiny-Search-Engine/files/9946306/large.txt)
