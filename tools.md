# Developer Tool Exploration

## Tool 1: Black

### What problem does this tool solve?
Black automatically formats Python code to maintain consistent formatting and improve readability without requiring developers to manually format everything.

### How did I use it?
I installed Black using pip install black, previewed its formatting changes using black --diff ., and applied them using black ..
### What did it find, change, or automate?
it found:
- all of my tab indents and changed to spaces (ew)
- numerous lines of code that did not follow PEP 8 formatting such as lists and other various lines
it changed my formatting, fixed a few things that did make it look nicer and more readable but worst of all it changed my tab indentation to spaces, disgusting ew, never again
### What did I change in response?
I kept the improvements Black made to the layout of lists, function arguments, and other long lines. However, I changed all of my indentation back to tabs instead of four spaces (ew).
### Before and After
before:
```python
@pytest.mark.parametrize("obType, search, expected", [
	("1", "app", "apple"),
	("1", "Apple", "apple"),
	("2", "to", "tool"),
	("3", "100", "10"),
	("3", "1", "10")
], ids=["partial name", "name case", "partial category", "extra digit", "partial quantity"])
def test_search_partial(sample_inventory, obType, search, expected):
	# Act
	result = search_inventory(sample_inventory, obType, search)

	# Assert
	assert expected in result

```
after
```python
@pytest.mark.parametrize(
	"obType, search, expected",
	[
		("1", "app", "apple"),
		("1", "Apple", "apple"),
		("2", "to", "tool"),
		("3", "100", "10"),
		("3", "1", "10"),
	],
	ids=[
		"partial name",
		"name case",
		"partial category",
		"extra digit",
		"partial quantity",
	],
)
def test_search_partial(sample_inventory, obType, search, expected):
	# Act
	result = search_inventory(sample_inventory, obType, search)

	# Assert
	assert expected in result

```
### Would I use this tool again?
no, it changed all my tabs to spaces, never again. but on a slightly more serious note, the lack of configurability on what it looks for and what it automatically changes is very disappointing to me, with my continous disrespect of space indentation there is no way that i have found to be able to change that, and while im sure most people would find no issue with that it to me is not worth it to keep using this tool if say i am using a different formatting convention or a project's own coding standards.
---

## Tool 2: pytest-cov

### What problem does this tool solve?
pytest-cov, presumably standing for pytest coverage, when run looks through your testing suite and compares it to every line that it runs inside your other python files and checks which lines are not run from the project's testing suite.
### How did I use it?
I installed pytest-cov using pip install pytest-cov, ran it with 
`pytest --cov=. --cov-report=term-missing` and looked through the lines it marked as missing and what tests would be relevant to those lines and confirmed that the lines listed were not covered in my testing suite
### What did it find, change, or automate?
it found a number of ranges of lines that were not covered in my testing suite. the list is:
`44, 60-61, 69-70, 128-129, 136-201, 205`
### What did I change in response?
i removed 2 lines of code from update_quantity to fix the lines of 60-61 checking if newNumber is less than 0. it was more so a check on what happens when more lines are added to the coverage of pytest. i deleted the lines after exploring how i would add a test for it. i found it better to simply remove the code because it was unreachable due to earlier checks.
### Before and After
before
```bash
============================================================================= test session starts ==============================================================================
platform linux -- Python 3.12.3, pytest-9.2.0, pluggy-1.7.0
rootdir: /home/yin0yang0demon/Documents/vscode stuff/CPS310/Homework/hw4/HW1
plugins: platformdirs-4.14.9, cov-7.1.0
collected 44 items                                                                                                                                                             

test_inventory_manager.py ............................................                                                                                                   [100%]

================================================================================ tests coverage ================================================================================
_______________________________________________________________ coverage: platform linux, python 3.12.3-final-0 ________________________________________________________________

Name                        Stmts   Miss  Cover   Missing
---------------------------------------------------------
itemObject.py                   8      0   100%
main.py                       149     62    58%   34, 49-50, 57-58, 113-114, 121-188, 191
test_inventory_manager.py     126      0   100%
---------------------------------------------------------
TOTAL                         283     62    78%
============================================================================== 44 passed in 0.19s ==============================================================================
```
after
```bash
====================================================================== test session starts ======================================================================
platform linux -- Python 3.12.3, pytest-9.2.0, pluggy-1.7.0
rootdir: /home/yin0yang0demon/Documents/vscode stuff/CPS310/Homework/hw4/HW1
plugins: platformdirs-4.14.9, cov-7.1.0
collected 44 items                                                                                                                                              

test_inventory_manager.py ............................................                                                                                    [100%]

======================================================================== tests coverage =========================================================================
________________________________________________________ coverage: platform linux, python 3.12.3-final-0 ________________________________________________________

Name                        Stmts   Miss  Cover   Missing
---------------------------------------------------------
itemObject.py                   8      0   100%
main.py                       146     60    59%   44, 66-67, 125-126, 133-198, 202
test_inventory_manager.py     126      0   100%
---------------------------------------------------------
TOTAL                         280     60    79%
====================================================================== 44 passed in 0.22s =======================================================================

```
### Would I use this tool again?
i would absolutely use this tool again, it found errors without changing anything leaving me able to figure out what was wrong with it while also clearly telling me where i needed to look. and it made genuine improvements to my code had i made more of an effort to look through all of the code, one small snippit i figure was enough to see it's effect
---

## Overall Reflection
not all development tools are needed or wanted by everyone, black definitely has its use cases, and ignoring the indentation scandal it made improvements to the formatting of my code, but the lack of configuration of how it formats it is a big drawback in my opinion. in tools such as pytest-cov the documentation page lists out configuration options which is appreciated, but it also doesnt force any unwanted changes to your code, while also prompting a developer to look over very specific parts of their code to either add a pytest or change the code in some way.