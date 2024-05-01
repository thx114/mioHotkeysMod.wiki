


#### `mioevent()`
> print all events  
  
  
#### `hotkey`
> all hotkey id  
  

#### `edithotkey(id,{key?:string[],value?:Function})`
> edit hotkey  
> ```  
> edithotkey(
> hotkey.NetTool.LevelDown,
> {key:['shift', 'KeyA']}
> ) 
> ```
> eidt NetTool.LevelDown key to shift+A  

#### `RE():map`
> ```
> RE(
> ['shift','KeyA'],async()=>{},
> ['shift','KeyB'],async()=>{},
> ['shift','KeyC'],async()=>{}
> )
> ```
#### `setNativeValue(e:Element,value:string)`
> set value to a HTMLElement


#### `rif(e?:Element|Element[]|RIF):RIF`  
> RIF :  
> `.class(className:string)`: like .querySelectorAll(.$className$)  
> `.id(id:string)`: like  .querySelectorAll(#$className$)  
> `.isId(id:string)`   
> `.hasHtml(html:string)`  
> `.isHtml(html:string)`  
> `.hasStyle(styles:string)`  
> `.isStyles(styles:string)`  
> `.state(className:string)`: set stateClassName (for enable/disable)  
> `.click`: click all  
> `.enable`: enable all  
> `.disable`: disable all  
> `.item`: first_item  
> `.setValue(value:string)`: same as setNativeValue   
> `.all`: All child elements of the current items.   
> `.before`: All previousElementSibling of the current items.   
> `.next`: All nextElementSibling of the current items.   
> `.first`: All firstElementChildof the current items.   
> `.index(index:number)`: All index item the current items.    

#### `async delay(ms:number)`
> time delay
#### `addevent(type:mioEvent,func: Function|Map, id>: string)`
> ```
> addevent('MOUSE_EVENTS',async()=>{console.log(rif().class('tooltip-fade-in_S9n'))})
> ```
> ```
> addevent('HOTKEY_ITEMS',RE(
> ['shift','KeyQ'],async()=>{
> console.log('shit+q')
> }
> ))
> ```