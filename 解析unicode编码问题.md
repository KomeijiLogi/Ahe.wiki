一般老旧的方案是使用eval或者unescape这两个方案，
查询api文档后发现其实直接用decodeURI就行，
例如：
let str='\u6587\u4EF6\u201C/BPM/ZYGetSignList.ashx\u201D\u4E0D\u5B58\u5728\u3002';
str2=decodeURI(str);
console.log(str2);

这样就可以直接解析出来