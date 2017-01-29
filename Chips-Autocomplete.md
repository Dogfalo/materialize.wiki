Assuming you've imported the `ui.materialize` module in your project already and have been using its features and just want to add `chips`.

To get the `chips-autocomplete` to work in an Angular app, it must be placed in an `$(document).ready(function () {}` or `angular.element` if you imported jQuery and placed it before angular in your project.

I've taken the following approach. In my controller inside a component called `chips.component.js`
 
```
angular.element( document ).ready(function () {

  // we query select the chips class and save to a variable prefixed with $ to denote a jQuery "object"
  var $chips = angular.element('.chips'); 

  // dummy data object for out autocomplete
  var autocompleteData = {
    'Apple': null,
    'Microsoft': null,
    'Google': null
  }

  var data = {
    'Facebook': null,
    'Twitter': null
  }
  
  // Since material_chip accepts an object we can then just nest the initial data,
  // and the autocompleteData. 
  $chips.material_chip({
    data: data,
    autocompleteData: autocompleteData
  })

  // Here we can easily use these functions to manipulate and persist changes as needed
  $chips.on('chip.add', function (e, chip) {
    // do something with the chip
  }

  $chips.on('chip.delete', function (e, chip) {
    // do something with the chip
  }

  $chips.on('chip.select', function (e, chip) {
    // do something with the chip
  }

})
```

chips.component.html
```
<div class="chips chips-initial chips-autocomplete"></div>
```
