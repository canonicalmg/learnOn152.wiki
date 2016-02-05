# Using Jquery to edit DOM in meteor
In order to get jquery to work with meteor, you have to make sure the DOM has loaded first. example:
</br>
  `Template.body.rendered = function () { `
    `var theval = $("#id2").text();`
    `$('#button2').click(function(){`
      `$("#testDiv").append("<p>" + theval + "</p>");`
    `});`

#Querying Models in meteor
`var thisTask2 = Tasks.findOne({`
        `pseudoID: 1`
      `});`
Returns the task with a pseudoID of 1