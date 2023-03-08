# Guidelines for contributing code

- create dedicated branch to make your changes (meaningful name!)
preferably clone from master or master-dev

- functions need to have a header, see existing functions for structure
- functions, variables, etc. need to have a meaningful name
- add comments to explain why you do something

- fill in commit summary and description

- test your changes, or ask someone else to test them
preferably create a unit test for new functions: PredSim/Tests/test_(function name)

- make a pull request to the branch master-dev
	* set a meaningful name
	* fill in the description with some context on the change you propose
	* preferably set the fields "Reviewers"," Labels", and if applicable "Development"