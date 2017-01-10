爬虫Monitor UI 设计

形式： 网页 
采用框架 jetty + jifinal
特点： 热部署,监控爬虫状态

Add new project :  path       Main Class ?
successfully, add to project list
faild, stackflow


 Crawler crawler =ClassForName().newInstance(); 
 Moniter moniter = crawler.getMoniter();
 
 
 moniter : successful xxxx
           faild      xxxx
		   state      running/stopped/block/waiting
		   seed                                     
		   index page