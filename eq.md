Abstract： Crawler Framework is a tool that can help the developers  developing crawler program. The framework abstracts the problem that  crawler will meet and gives some reasonable solution so that developers can develop their own programs quickly and focus on the core function .
	This paper will talk about how to use java to make a small, easy and full functioning Java crawler Framework. This framework offers many API to help user getting information from website．It also supports different Strategy and other useful function. 
	Using this crawler framework, developers only need to write a bit code to develop their crawler program quickly.

一般较为大型的网站都会有反爬虫系统，因为以下原因：一、网站不希望本身数据轻易泄露；二、低级的爬虫程序会对网站服务器造成压力。一般网站从三个方面反爬虫：用户请求的headers, 用户行为，动态加载。大多数网站都会采取前两种方法，而一些应用ajax的网站会采取第三种方法，这加大了爬取信息的难度。为了能顺利地爬取网站的信息，爬虫程序需要针对网站的反爬虫策略反反爬虫策略。
通过Headers反爬虫：简单来说就是对用户发起请求的Headers 进行验证，比如对Headers中的User-Agent 和Referer进行检测。这类反爬虫机制比较容易应对，可以在爬虫中添加Headers, 把浏览器 User-Agent 加入到headers中，还有就是将Referer修改为目标网站域名。
基于用户行为反爬虫：有些网站会检测用户的行为，例如同一个Ｉｐ短时间多次访问同一个页面，或者同一个账户短时间内进行多次相同的操作，等一些对普通用户来说是不合理的行为。对于这种情况，可以使用ＩＰ代理，每发起几次请求就换一次ｉｐ，以此来逃避网站的检测。还有就是调整发起请求的频率，避免在短时间内发起大量的请求。
动态页面的反爬虫：上述的情况大多都是出现在静态页面中，而有一些网站的数据是通过ａｊａｘ动态获得，或则通过ｊａｖａＳｃｒｉｐｔ生成的。对于这种情况，我们需要对网站的网络请求进行分析。如果能找到ａｊａｘ请求，并分析出具体的参数和含义，就能直接利用ｒｅｑｕｅｓｔ模拟ａｊａｘ请求。
