##### 移动端web开发适配方案首先应当考虑的是手淘团队的flexible.js
##### rem 指的是相对于body中font-size的大小 ,假设body中font-size设为20px ，在某个div中font-size设置2rem，那么实际上大小为20px*2=40px
#####  em 指的是相对于父层容器的font-size的大小，假设body里有个div1，这个div1又有个子元素div2 ，设置 `body font-size：20px`
#####  假设`div1 font-size:2em` 那么div1中字体大小是20px*2=40px 又假设 `div2 font-size:2em` 那么div2中字体大小实际上是(20px*2)*2=80px


***


##### vw 和vh 实际上是相对于viewpoint（视口）的宽度百分比和高度百分比 ,假设浏览器宽度为480px，那么1vw=480px/100=4.8px，vh同理

***


[移动端适配方案补充](https://github.com/simaQ/cssfun/issues/1)  
***
  [flexible.js使用](https://github.com/amfe/article/issues/17)