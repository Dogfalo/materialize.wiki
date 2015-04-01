Backbone.js

Regarding issue I've posted yesterday we added workaround with
setting active class in backbone onShow event
`input_selector = 'input[type=text], input[type=password], input[type=email], input[type=url], input[type=tel], ' +`
`'input[type=number], input[type=search], textarea, .datepicker';`
`rootEl.find(input_selector).each(function(index, element) {`
`if (element.value.length) {`
`$(this).siblings('label, i').addClass('active');`
`}`
`});`

by :borodaalex