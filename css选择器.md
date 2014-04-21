如下即可定义一个解析器来解析抓取的数据或者中间数据

                                {
                                    "action": "parser",
                                    "setField": "img",
                                    "rule": ".entry_cover .cover_img"
                                },

rule定义的方式就是标准css选择器，这里采用的是bs4库