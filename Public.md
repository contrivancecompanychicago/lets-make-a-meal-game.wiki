# GUPSY

***
## Gratifications Uses Personality Study from Yale University

***
### The Breakfast Decision Tree
`let url = 'https://api.sheety.co/2038ea59d35e3cf806679a2706330dc9/whatToMakeOfGiTableCleaned/2LevelBreakfastDecisionTree';
fetch(url)
.then((response) => response.json())
.then(json => {
  // Do something with the data
  console.log(json.2LevelBreakfastDecisionTrees);
});