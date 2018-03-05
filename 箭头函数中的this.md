####### 箭头函数中的this是根据词法作用域（即静态作用域）来决定的，在函数调用前就已经明确确定了，这点与匿名函数不同，匿名函数的作用域是动态作用域，一般就是指向函数本身，或者绑定函数的对象 ,所以下列代码中用箭头函数是不能直接获取到想要的结果的


***
jQuery 写法:
$("#mxlist").find("input").each(function(){

    $(this).on('input',function(){
        //函数体
        //这里this指向的就是找到的input 
    });
});

***
$("#mxlist").find("input").each(()=>{
    
   $(this).on('input',()=>{
        //函数体
        //这里this可能指向的是windows，根据静态作用域来
    });
});