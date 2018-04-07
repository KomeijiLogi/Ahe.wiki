 
Number('123').toLocalString('zh', {minimumFractionDigits:2,maximumFractionDigit:2,useGrouping:false});  //取两位小数，对不足的取0补充

minimumFractionDigits:最小小数位
maximumFractionDigit:最大小数位

var date=new Date();
date.toLocalString('zh',{hour12:false}); //获取当前时间格式yyyy-MM-dd hh-mm-ss 24小时制

hour12: 12小时制 ，如果为true 则为上午 下午 hh-mm-ss

抛砖引玉，更多的内容，请查看Number.toLocalString 和Date.toLocalString的使用
