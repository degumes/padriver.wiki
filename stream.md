# export stream emitters
```js
const mostcreate = require('@most/create')

const streamtap = {}
streamtap.add = function(){ console.log("not yet")}
streamtap.end = function(){}
streamtap.err = function(){}

stream = mostcreate.create((add,end,err)=>{
    streamtap.add = add
    streamtap.end = end
    streamtap.err = err
})
```

Recall lazy activation
```js
streamtap.add("hello world")

stream.observe(console.log)

streamtap.add("hello world 2")
```
