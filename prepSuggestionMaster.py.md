# Overview
prepSuggestionMaster.py is a backend function which iterates through a list of search suggestion seeds (partial searches and key phrases for indexed websites), and elaborates them through a Google search on a request library to create a CSV file called suggestionMaster.csv. suggestionMaster.csv is used to populate the search trie of searchSuggestion.py.
# Execution
To execute, simply integrate with a project and run:
prepSuggestionMaster()
# Documentation
The creation of a readable, compatible data set of auto-suggestions accounts for the bulk of what makes the auto-suggestions usable and partially accurate.  The end-user of the search engine will not interact with prepSuggestionMaster directly, it is strictly an ancillary backend helper function. Firstly, a list of search seeds are created in a text file called suggestionSeeds.txt. There are currently 205 seeds in the text file ranging among the categories indexed by the index portion of the project. Each of those 205 seeds are elaborated by searching for them through Google with the help of an open source HTTPs library called requests. Each seed is elaborated to a list of up to eight search suggestions and autocompletions by grabbing the argument of the Google search. This list of up to eight search suggestions is then stored in a larger two-dimensional list of lists. Finally, with the help of the built-in CSV library of Python, this array is written to a CSV called suggestionMaster.CSV. The CSV file of all of the autosuggestions is bulk loaded into an object of the SearhSuggestion() trie at the outset of the search engine process. A sequence diagram is given below of the setup process for the trie data structure.

<img width="484" alt="Screenshot 2022-11-06 at 8 17 55 AM" src="https://user-images.githubusercontent.com/97369256/200182799-2efd4907-0ca9-4088-bf51-c678d8fea2c0.png">

# Testing

An empty list and an extremely large list were tested through the files "empty.txt" and "large.txt" 

[empty.txt](https://github.com/justinmgarrigus/Tiny-Search-Engine/files/9946305/empty.txt)
[large.txt](https://github.com/justinmgarrigus/Tiny-Search-Engine/files/9946306/large.txt)
