# Richard 
* Working on Numbers component
* Update state properties displayValue and prevValue
* Update according to state property waitingforVal. If true than update prevValue with display value and update display value with button clicked value. If false than update display value with button clicked value
* Number component consists of all the numbers and decimal point operation

# Tarek

* Working on the operation component
* Update state properties operation and waitingforVal 
* If (+,-,x,/) is clicked and waitingForVal is false then
* *  if operation is not null than compute the operation stored using displayValue and prevValue than update display value and prevValue to the result, then update operation to the button clicked operator and set waitingForVal to true
* * Else if operation is null than update operation to the button clicked value and update prevValue to displayValue, than set waitingForVal to true.
* If waitingForVal is true then do not allow another operation to be pressed.

# Day 1 Feb 4 2019:
* We created an empty react app than we created an empty app.js than we created a Calculator component which we created the skeleton for the calculator. We decided the Calculator component will have Number components and Operation components.

# Day 2 Feb 5 2019:
* We rendered the buttons on the page. Add event listeners to the each button and displayed the data in the console.log 
* Created 3 app class functions. The changeState function is passed as prop object through components and it is invoked in the buttons event handler. The changeState accepts button value than decided what function to pass it to. If buttonVal is a number than pass the buttonVal to handleNumber function in app class, otherwise pass to handleOperation function in app class. 
* Created Numbers component and Operator component 
* Created services folder that has all the arithmetic functions that do the arithmetic and make the skeleton of the information to be changed in the state. The output of the arithmetic function is expected to be passed in the setState
