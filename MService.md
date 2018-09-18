## Softwares
1)MYSQL (mysql-5.7.22-macos10.13-x86_64.dmg) 
  https://downloads.mysql.com/archives/community/

2)JDK (jdk-7u51-macosx-x64.dmg)
  http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html   
  Actually required the above version but this old version was not supporting in MAC so installed  jdk-7u80-macosx-x64.dmg

3)Apache tomcat (apache-tomcat-7.0.42.zip)   
  https://archive.apache.org/dist/tomcat/tomcat-7/v7.0.42/bin/

4)Eclipse Neon




	private  void setSearchCriteria(){
		Properties prop = util.loadPoroperties(MServiceConstants.SEARCH_PROPERTIES);
		countryMap = new TreeMap<String,String>();
		currencyShortNames = new TreeMap<String,String>();
		currencyFullNames = new TreeMap<String,String>();
		hotelInfos = new TreeMap<String,String>();
		String countryUrl = prop.getProperty(MServiceConstants.COUNTRY_SML);
		String [] countries = countryUrl.split(MServiceConstants.COMMA);
		for(String country :countries){
			if(!country.trim().equals(MServiceConstants.EMPTY_STRING)){
				countryMap.put(country.trim(),prop.getProperty(country));
			}
		}
		String currencyUrl = prop.getProperty(MServiceConstants.COUNTRY_CURRENCIES);
		String [] currencyProp = currencyUrl.split(MServiceConstants.COMMA);
		
		for(String cp :currencyProp){
			if(!cp.trim().equals(MServiceConstants.EMPTY_STRING)){
				String tt =cp.replace(MServiceConstants.DOT,MServiceConstants.COMMA);
				String [] key = tt.split(MServiceConstants.COMMA);
				if(key.length==2){
					currencyShortNames.put(key[0].trim(),key[1]);
					currencyFullNames.put(key[1].trim(),prop.getProperty(cp));
				}
			}
		}
		String hotelInfo = prop.getProperty(MServiceConstants.HOTEL_INFO);
		String [] hotlInfos = hotelInfo.split(MServiceConstants.COMMA);
		for(String hotlInfo :hotlInfos){
			if(!hotlInfo.trim().equals(MServiceConstants.EMPTY_STRING)){
				hotelInfos.put(hotlInfo.trim(),prop.getProperty(hotlInfo));
			}
		}
	}