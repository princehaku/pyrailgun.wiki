## Json任务对象

在pyrailgun里面所有json对象均需要实现任务说明

json任务对象有三种

### 基础任务对象

```
  {
            "action": "main",
  }
```
一个任务必须以它开始，它其实什么都不会做

一般从它开始就会开始包含子任务

### 抓取任务对象

```
  {
            "action": "fetcher",
            "url": "http://www.verycd.com/base/cartoon/page${0,1}${0,1}",
            "headers" : {
                "Cookie" : "abc=123"
            },
  }
```
这种对象用于定义一个抓取任务，会去执行你定义的抓取url

### 解析任务对象

```
  {
            "action": "parser",
            "setField": "description",
            "rule": "#contents_more",
            "pos": 0,
            "strip": "true"
  }
```
这种对象定义一个解析器任务，会依据你提供的信息进行对输入的数据进行解析处理

它以一个输入对应一个输出进行解析

参数setField用于将解析后的数据存放进以它为key的数据中，方便最后的处理或者向子任务传递

参数rule用于用css的方式从html数据中提取需要的部分

参数pos用于在rule选择出多个数据节点的时候选择其中一部分进行处理

参数strip用于将结果html进行去tags化处理

## 子任务的处理

```
    "subaction": []
```

你可以用这个来定义当前任务处理完后继续处理其他任务

比如

```
{
  "action": "fetcher",
  "subaction": [
      {"action": "parser"},
      {"action": "parser"}
  ]
}
```
这样的结构会在(抓取1)完第一次后用抓取后的(结果1)进行(解析1)和(解析2)

另外一个形式

```
{
  "action": "fetcher",
  "subaction": [
      {
          "action": "parser"
          "subaction": [
             {"action": "parser"}
           ]
      }
  ]
}
```
这样的结构会在(抓取1)完第一次后用抓取后的(结果1)进行(解析1)，然后再用解析1的结果进行(解析2)

## json实例

```
{
    "action": "main",
    "name": "vc cartoon",
    "subaction": [
        {
            "action": "fetcher",
            "url": "http://www.verycd.com/base/cartoon/page${0,1}${0,1}",
            "headers" : {
                "Cookie" : "abc=123"
            },
            "subaction": [
                {
                    "action": "parser",
                    "subaction": [
                        {
                            "action": "shell",
                            "subaction": [
                                {
                                    "action": "parser",
                                    "setField": "img",
                                    "rule": ".entry_cover .cover_img"
                                },
                                {
                                    "attr": "href",
                                    "action": "parser",
                                    "subaction": [
                                        {
                                            "action": "fetcher",
                                            "url": "http://www.verycd.com${#src}",
                                            "subaction": [
                                                {
                                                    "action": "parser",
                                                    "setField": "description",
                                                    "rule": "#contents_more",
                                                    "strip": "true"
                                                }
                                            ]
                                        }
                                    ],
                                    "setField": "src",
                                    "pos": 0,
                                    "rule": "a"
                                },
                                {
                                    "action": "parser",
                                    "setField": "score",
                                    "rule": ".entry_cover .score",
                                    "strip": "true"
                                },
                                {
                                    "action": "parser",
                                    "setField": "dest",
                                    "rule": ".bio a"
                                }
                            ],
                            "group": "default"
                        }
                    ],
                    "rule": ".entry_cover_list li"
                }
            ]
        }
    ]
}
```