##### vue 支持事件修饰符和按键修饰符，这就很有意思了，
##### 事件修饰符有
`.prevent
.capture
.self
.once`
##### 比如event.preventDefault(),就可以通过加.prevent的修饰符来实现

***

##### 按键修饰符基本包含了所有按键 ，比如 `@keyup.ctrl='doSth()'` 即代表包含Ctrl按键触发doSth函数，包括组合键，比如Ctrl+Shift
##### 除此之外，还有个.exact的修饰符用来保证单一按键触发,比如上文中提到的doSth改写成`@keyup.ctrl.exact='doSth()'`,这样的话组合键就不会触发事件，只有单一Ctrl才会触发这一事件

***
##### 还包括鼠标三键的修饰符,right,left,middle 
##### .once只触发一次