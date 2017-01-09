//define UrlsPool
`       
     public class UrlsPool {
	
        private Queue<String> targetUrls = new PriorityQueue();
	
	private Queue<String> helpUrls = new PriorityQueue();
	
	private Set<String> haveVisted = Collections.newSetFromMap(new ConcurrentHashMap<String, Boolean>());
	
	private String seed;
	
	public String getNextTraget(){
		return "";
	}
	
	public void addHaveVisted(String url){
		haveVisted.add(url);
	}
	
	public String getTragetUrl(){
		return targetUrls.poll();
	}
	
	public void add(List urls){
		
	}

	public String getSeed() {
		
		return seed;
	}		
    }`
