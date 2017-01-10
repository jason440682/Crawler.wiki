package com.gdufs.graduate.myturn.core;

import java.util.List;

import com.gdufs.graduate.myturn.connect.Connector;
import com.gdufs.graduate.myturn.utils.UrlsPool;
import com.gdufs.graduate.myturn.webObject.Page;

public abstract class Crawler implements Runnable {

	private Page page;

	private Constant constant;
	
	private String currUrl;

	private UrlsPool urlsPool;
	
	private Connector connector;
	// provide  for the user to reridde
	public abstract void process(Page page);

	@Override
	public void run() {
	    currUrl = urlsPool.getTragetUrl();
           
            //if return 404,500... ?     
	    page = connector.getPage(currUrl);
	    
            List<String> urls = page.getUrls();
	    urlsPool.add(urls);
	    process(page);  
	}

	private void setConfig(MainConfig config){
	    constant  = new Constant();
	    urlsPool  = new UrlsPool();
	    config.configConstant(constant);
	    config.configUrl(urlsPool);
	}

	private void initCrawler(){
		connector = new Connector();
	    page = connector.getPage(urlsPool.getSeed());
	    List<String> urls = page.getUrls();
	    urlsPool.add(urls);
	    process(page);  
	}

	public void start() {
	    initCrawler();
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