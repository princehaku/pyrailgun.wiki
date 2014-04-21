如下即可定义一个解析器来解析抓取的数据或者中间数据

    {
        "action": "parser",
        "setField": "img",
        "rule": ".entry_cover .cover_img"
    }

setField字段用于将中间结果暂存于此

子任务中就可以用${#img}这样的[参数传递]方式进行获取值

    {
		"action": "fetcher",
		"url": "http://www.verycd.com${#src}",
		"subaction": [
			{
    }
    

如果我们想获得元素的属性，而非html内容 可以使用"attr": 参数获取属性

如下可以获取a标签的href属性

    {
        "attr": "href",
        "action": "parser",
        "setField": "src",
        "pos": 0,
        "rule": "a"
    },

如果得到的标签有多个  可以使用pos属性来指定使用第几个作值传入

strip属性值包含true和false 决定是否对抓取到的html进行去 html标签工作

rule定义的方式就是标准css选择器，实现采用的是bs4库