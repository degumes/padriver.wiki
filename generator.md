Generator as animationFrame's callback

```js
function* genloop(){
    const delta = 500    //miliseconds
    let t0 = 0
    while(true){
        const t = yield
        if(t-t0 > delta){
            console.log(`yielded t = ${t}; delta = ${t-t0}`)
            t0 = t
        }
        requestAnimationFrame(gl)
    }
}

const _gl = genloop()
_gl.next()
const gl = _gl.next.bind(_gl)

requestAnimationFrame(gl)
```