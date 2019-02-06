**Sample state change for 5 + 6 x 4 = **

**5**                                  
`state={
       displayVal:5,
       prevVal:null,
       operation:null,                                   
       waitingForVal:false
}`
------------------------------
**+**

`state={
       displayVal:'5',
       prevVal:'5',
       operation:'+',
       waitingForVal:true
}`

**6**

`state={
       displayVal:'6',
       prevVal:'5',
       operation:'+',
       waitingForVal:false
}`

**x**

`state={
       displayVal:'11',
       prevVal:'11',
       operation:'x',
       waitingForVal:true
}`

**4**

`state={
       displayVal:'4',
       prevVal:'11',
       operation:'x',
       waitingForVal:false
}`

**=**

`state={
       displayVal:'44',
       prevVal:44',
       operation:'x',
       waitingForVal:false
}`
        