# Overview
searchSuggestion.py is in essence a prefix search tree which recursively searches through the characters of a search string until a final termination flag is met, wherein the found phrase is appended to a list of possible search suggestions. The raw data for the trie is found in suggestionMaster.csv under the data section. Searches occur in O(n) time complexity with a necessarily larger O(n) space complexity. 
# Execution
To prep a search:
1. Instantiate a trie object with object = SearchSuggestion()
2. Use the batch insert function iteratively for 2D lists or normally with 1D lists with object.batch_insert(List)
3. To insert just one phrase use object.insert(string)

Then a search for autosuggestions can be performed with:
alternateSearches = object.search(string)
Where alternateSearches is a list.

# Documentation

The class  SearchSuggestion is an example of a trie data structure. A trie is  a search tree which builds searched words from preceding characters recursively until an endOfWord flag is reached. In this case the store words are the auto-suggestion and auto-completion results generated and stored in suggestionMaster.csv. A trie of pre-stored phrases and words is much faster than a more robust or accurate n-gram model for language. Given that the auto-suggest and auto-completion portions of the project are secondary, they should not take longer than the searches themselves (required to close to a second per search). Each node contains its data, a list of its children nodes, and a boolean endOfWord flag. Searches and inserts begin at the root node. The first prefix datum of the string is then checked, the search proceeds to the child which contains this first prefix, then the second prefix character is checked and the search proceeds to that child recursively  until a node is met with a true endOfWord flag, at which time the desired word is built and returned to a list of results in the case of a search. In the case of an insertion, the final prefix is deposited at its final node and the final node’s endOfWord flag is set to true. An example state diagram is given below.

<img width="641" alt="Screenshot 2022-11-06 at 9 51 03 AM" src="https://user-images.githubusercontent.com/97369256/200180702-acc40311-98b2-4f90-ab05-232e1dcdea43.png">

# Testing

A unit test was created to test a few options for outliers and strange syntax. Further examples can be seen in the demo video attached below.
'
import unittest

class TestSearchSuggestion(unittest.TestCase):

    def emptyTrie(self):
        s = SearchSuggestion()
        self.assertEqual(s.search('test'), [])
        self.assertEqual(s.search(''), [])

    def insert(self):
        s = SearchSuggestion()
        s.insert("computer")
        self.assertEqual(s.search('c'), ["computer"])
        self.assertEqual(s.search('b'), [])

    def strangeFormatSpacing(self):
        s = SearchSuggestion()
        s.insert("computer")
        self.assertEqual(s.search('   c'), ["computer"])
        self.assertEqual(s.search('c   '), ["computer"])
        self.assertEqual(s.search(' c '), ["computer"])

    def batchInsert(self):
        s = SearchSuggestion()
        s.batch_insert(["computer", "science", "programming"])
        self.assertEqual(s.search('p'), ["programming"])

    def emptySearchString(self):
        s = SearchSuggestion()
        s.batch_insert(["computer", "science", "programming"])
        self.assertEqual(s.search(''), [])
        self.assertEqual(s.search('  '), [])

    def noMatch(self):
        s = SearchSuggestion()
        s.batch_insert(["computer", "science", "programming"])
        self.assertEqual(s.search('d'), [])

    def hugeWord(self):
        s = SearchSuggestion()
        s.insert("how do computers thrive when they are made to be larger than every other possible new technology on the market because they need help too")
        self.assertSetEqual((s.search('h')), ["how do computers thrive when they are made to be larger than every other possible new technology on the market because they need help too"])

'

