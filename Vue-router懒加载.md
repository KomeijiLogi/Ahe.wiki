##### vue路由的懒加载顾名思义，就是按照需要进行加载，而不是一次全部加载
##### 通常状态下在路由中的写法是
***

`import NewsDetail from '@/views/NewsDetail'`
***
##### 懒加载模式下的写法是

***
`const NewsDetail =r=>require.ensure([],()=>r(require('@/views/NewsDetail')))`

***
##### 或者

***
`const NewsDetail=r=>require(['@/views/NewsDetail'],resolve)`

***
