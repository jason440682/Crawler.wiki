package com.gdufs.graduate.myturn.core;

import java.util.List;

import com.gdufs.graduate.myturn.connect.Connector;
import com.gdufs.graduate.myturn.thread.ThreadPool;
import com.gdufs.graduate.myturn.utils.UrlManager;
import com.gdufs.graduate.myturn.webObject.Page;
import com.gdufs.graduate.myturn.webObject.UrlBean;
import com.gdufs.graduate.myturn.webObject.UrlType;

public abstract class Crawler implements Runnable {

	private Page page;

	private static Constant constant;
		
	private static UrlManager urlsManager;  
	
	private static ThreadPool threadPool; 
	
	private UrlBean currUrl;
	
	private Connector connector;
	
	
	// provide  for the user to reridde
	public abstract void process(Page page);

	@Override
	public void run() {
	    while(true){
	    	if(connector == null){
	    		System.out.println("Connect is null");
	    	}
	    	currUrl = urlsManager.getNextUrl(); 
			
			if(currUrl!=null){
				page = connector.getPage(currUrl.getUrl());
			    
			    List<String> urls = page.getUrls();
			    
			    urlsManager.add(urls);
			    
			    if(currUrl.getType() == UrlType.TARGET){  //target
			    	process(page);
			    }
			    
			    urlsManager.addHaveVisted(currUrl);
			}else{
				threadPool.threadWait(this);
			}
	    }
		
	  
	}

	public void setConfig(MainConfig config){
	    constant  = new Constant();
	    urlsManager  = new UrlManager(constant.getCrawlerMode());
	    config.configConstant(constant);
	    config.configUrl(urlsManager);
	}



	public void start() {
		connector = new Connector(); //TODO problem  
	    
		//create the Thread
	    for(int i=0;i<constant.getThreadNum();i++){
	        Crawler crawlerthis;
	        try {

	            crawlerthis = this.getClass().newInstance(); //Create a crawler object that user define
	            Thread thread = new Thread(crawlerthis);  
	            thread.start();  

	        } catch (InstantiationException e) {

	            e.printStackTrace();
	        } catch (IllegalAccessException e) {

	            e.printStackTrace();
	        }

	    }

	}
}