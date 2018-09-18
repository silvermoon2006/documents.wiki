## Softwares
1)MYSQL (mysql-5.7.22-macos10.13-x86_64.dmg) 
  https://downloads.mysql.com/archives/community/

2)JDK (jdk-7u51-macosx-x64.dmg)
  http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html   
  Actually required the above version but this old version was not supporting in MAC so installed  jdk-7u80-macosx-x64.dmg

3)Apache tomcat (apache-tomcat-7.0.42.zip)   
  https://archive.apache.org/dist/tomcat/tomcat-7/v7.0.42/bin/

4)Eclipse Neon



```java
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
```

```properties
country =Afghanistan,Albania,Algeria,AmericanSamoa,Andorra,Angola,Anguilla,Antarctica,AntiguaAndBarbuda,Argentina,Armenia,Aruba,Australia,Austria,Azerbaijan,Bahamas,Bahrain,Bangladesh,Barbados,Belarus,Belgium,Belize,Benin,Bermuda,Bhutan,Bolivia,BosniaAndHerzegovina,Botswana,Brazil,BruneiDarussalam,Bulgaria,BurkinaFaso,Burundi,Cambodia,Cameroon,Canada,CapeVerde,CaymanIslands,CentralAfricanRepublic,Chad,Chile,China,ChristmasIsland,CocosIslands,Colombia,Comoros,Kinshasa,Brazzaville,CookIslands,CostaRica,IvoryCoast,Croatia,Cuba,Cyprus,CzechRepublic,Denmark,Djibouti,Dominica,DominicanRepublic,EastTimor,Ecuador,Egypt,ElSalvador,EquatorialGuinea,Eritrea,Estonia,Ethiopia,FalklandIslands,FaroeIslands,Fiji,Finland,France,FrenchGuiana,FrenchPolynesia,FrenchSouthernTerritories,Gabon,Gambia,Georgia,Germany,Ghana,Gibraltar,GreatBritain,Greece,Greenland,Grenada,Guadeloupe,Guam,Guatemala,Guinea,GuineaBissau,Guyana,Haiti,HolySee,Honduras,HongKong,Hungary,Iceland,India,Indonesia,Iran,Iraq,Ireland,Israel,Italy,Jamaica,Japan,Jordan,Kazakhstan,Kenya,Kiribati,KoreaNorth,KoreaSouth,Kosovo,Kuwait,Kyrgyzstan,Lao,Latvia,Lebanon,Lesotho,Liberia,Libya,Liechtenstein,Lithuania,Luxembourg,Macau,Macedonia,Madagascar,Malawi,Malaysia,Maldives,Mali,Malta,MarshallIslands,Martinique,Mauritania,Mauritius,Mayotte,Mexico,Micronesia,Moldova,Monaco,Mongolia,Montenegro,Montserrat,Morocco,Mozambique,Myanmar,Namibia,Nauru,Nepal,Netherlands,NetherlandsAntilles,NewCaledonia,NewZealand,Nicaragua,Niger,Nigeria,Niue,NorthernMarianaIslands,Norway,Oman,Pakistan,Palau,PalestinianTerritories,Panama,PapuaNewGuinea,Paraguay,Peru,Philippines,PitcairnIsland,Poland,Portugal,PuertoRico,Qatar,ReunionIsland,Romania,RussianFederation,Rwanda,SaintKittsAndNevis,SaintLucia,SaintVincent,Samoa,SanMarino,SaoTome,SaudiArabia,Senegal,Serbia,Seychelles,SierraLeone,Singapore,Slovakia,Slovenia,SolomonIslands,Somalia,SouthAfrica,SouthSudan,Spain,SriLanka,Sudan,Suriname,Swaziland,Sweden,Switzerland,Syria,Taiwan,Tajikistan,Tanzania,Thailand,Tibet,TimorLeste,Togo,Tokelau,Tonga,TrinidadAndTobago,Tunisia,Turkey,Turkmenistan,Turks,Tuvalu,Uganda,Ukraine,UnitedArabEmirates,UnitedKingdom,UnitedStates,Uruguay,Uzbekistan,Vanuatu,VaticanCity,Venezuela,Vietnam,VirginIslandsBritish,VirginIslandsUS,Wallis,WesternSahara,Yemen,Zambia,Zimbabwe
Afghanistan=Afghanistan
Albania=Albania
Algeria=Algeria
AmericanSamoa = American Samoa
Andorra=Andorra
Angola=Angola
Anguilla=Anguilla
Antarctica=Antarctica
AntiguaAndBarbuda =Antigua and Barbuda
Argentina=Argentina
Armenia=Armenia
Aruba=Aruba
Australia=Australia
Austria=Austria
Azerbaijan=Azerbaijan
Bahamas=Bahamas
Bahrain=Bahrain
Bangladesh=Bangladesh
Barbados=Barbados
Belarus=Belarus
Belgium=Belgium
Belize=Belize









country.currencies=Afghanistan.AFN,Albania.ALL,Algeria.DZD,AmericanSamoa.USD,Andorra.EUR,Angola.AOA,Anguilla.XCD,Antarctica.UNKNOWN,AntiguaAndBarbuda.XCD,Argentina.ARS,Armenia.AMD,Aruba.AWG,Australia.AUD,Austria.EUR,Azerbaijan.AZN,Bahamas.BSD,Bahrain.BHD,Bangladesh.BDT,Barbados.BBD,Belarus.BYR,Belgium.EUR,Belize.BZD,Benin.XOF,Bermuda.BMD,Bhutan.BTN,Bolivia.BOB,BosniaAndHerzegovina.BAM,Botswana.BWP,Brazil.BRL,BruneiDarussalam.BND,Bulgaria.BGN,BurkinaFaso.XOF,Burundi.BIF,Cambodia.KHR,Cameroon.XAF,Canada.CAD,CapeVerde.UKNOWN,CaymanIslands.KYD,CentralAfricanRepublic.XAF,Chad.XAF,Chile.CLP,China.CNY,ChristmasIsland.AUD,CocosIslands.AUD,Colombia.COP,Comoros.KMF,Kinshasa.UNKNOWN,Brazzaville.UNKNOWN,CookIslands.UNKNOWN,CostaRica.CRC,IvoryCoast.UNKNOWN,Croatia.HRK,Cuba.CUP,Cyprus.EUR,CzechRepublic.CZK,Denmark.DKK,Djibouti.DJF,Dominica.XCD,DominicanRepublic.DOP,EastTimor.UNKNOWN,Ecuador.USD,Egypt.EGP,ElSalvador.USD,EquatorialGuinea.XAF,Eritrea.ERN,Estonia.EUR,Ethiopia.ETB,FalklandIslands.FKP,FaroeIslands.UNKNOWN,Fiji.FJD,Finland.EUR,France.EUR,FrenchGuiana.EUR,FrenchPolynesia.XPF,FrenchSouthernTerritories.UNKNOWN,Gabon.XAF,Gambia.GMD,Georgia.GEL,Germany.EUR,Ghana.GHS,Gibraltar.GIP,GreatBritain.UNKNOWN,Greece.EUR,Greenland.DKK,Grenada.XCD,Guadeloupe.EUR,Guam.USD,Guatemala.GTQ,Guinea.GNF,GuineaBissau.XOF,Guyana.GYD,Haiti.HTG,HolySee.UNKNOWN,Honduras.HNL,HongKong.HKD,Hungary.HUF,Iceland.ISK,India.INR,Indonesia.IDR,Iran.IRR,Iraq.IQD,Ireland.EUR,Israel.ILS,Italy.EUR,Jamaica.JMD,Japan.JPY,Jordan.JOD,Kazakhstan.KZT,Kenya.KES,Kiribati.AUD,KoreaNorth.UNKNOWN,KoreaSouth.UNKNOWN,Kosovo.EUR,Kuwait.KWD,Kyrgyzstan.KGS,Lao.LAK,Latvia.EUR,Lebanon.LBP,Lesotho.LSL,Liberia.LRD,Libya.LYD,Liechtenstein.CHF,Lithuania.EUR,Luxembourg.EUR,Macau.MOP,Macedonia.MKD,Madagascar.MGA,Malawi.MWK,Malaysia.MYR,Maldives.MVR,Mali.XOF,Malta.EUR,MarshallIslands.USD,Martinique.EUR,Mauritania.MRO,Mauritius.MUR,Mayotte.EUR,Mexico.MXN,Micronesia.USD,Moldova.MDL,Monaco.EUR,Mongolia.MNT,Montenegro.EUR,Montserrat.XCD,Morocco.MAD,Mozambique.MZN,Myanmar.MMK,Namibia.NAD,Nauru.AUD,Nepal.NPR,Netherlands.EUR,NetherlandsAntilles.UNKNOWN,NewCaledonia.XPF,NewZealand.NZD,Nicaragua.NIO,Niger.XOF,Nigeria.NGN,Niue.NZD,NorthernMarianaIslands.USD,Norway.NOK,Oman.OMR,Pakistan.PKR,Palau.USD,PalestinianTerritories.ILS,Panama.USD,PapuaNewGuinea.PGK,Paraguay.PYG,Peru.PEN,Philippines.PHP,PitcairnIsland.NZD,Poland.PLN,Portugal,PuertoRico.EUR,Qatar.QAR,ReunionIsland.EUR,Romania.RON,RussianFederation.RUB,Rwanda.RWF,SaintKittsAndNevis.UNKNOWN,SaintLucia.XCD,SaintVincent.XCD,Samoa.WST,SanMarino.EUR,SaoTome.STD,SaudiArabia.SAR,Senegal.XOF,Serbia.RSD,Seychelles.SCR,SierraLeone.SLL,Singapore.SGD,Slovakia.EUR,Slovenia.EUR,SolomonIslands.SBD,Somalia.SOS,SouthAfrica.ZAR,SouthSudan.SSP,Spain.EUR,SriLanka.LKR,Sudan.SDG,Suriname.SRD,Swaziland.SZL,Sweden.SEK,Switzerland.CHF,Syria.SYP,Taiwan.TWD,Tajikistan.TJS,Tanzania.TZS,Thailand.THB,Tibet.UNKNOWN,TimorLeste.USD,Togo.XOF,Tokelau.NZD,Tonga.TOP,TrinidadAndTobago.TTD,Tunisia.TND,Turkey.TRY,Turkmenistan.TMT,Turks.USD,Tuvalu.AUD,Uganda.UGX,Ukraine.UAH,UnitedArabEmirates.AED,UnitedKingdom.GBP,UnitedStates.USD,Uruguay.UYU,Uzbekistan.UZS,Vanuatu.VUV,VaticanCity.EUR,Venezuela.VEF,Vietnam.VND,VirginIslandsUS.UNKNOWN,Wallis.XPF,WesternSahara.UNKNOWN,Yemen.YER,Zambia.ZMW,Zimbabwe.USD

Afghanistan.AFN=Afghan Afghani
Albania.ALL=Albanian Lek
Algeria.DZD=Algerian Dinar
AmericanSamoa.USD =United States dollar
Andorra.EUR=European Euro
Angola.AOA=Angolan Kwanza
Anguilla.XCD=East Caribbean Dollar
Antarctica.UNKNOWN=UNKNOWN
AntiguaAndBarbuda.XCD =East Caribbean Dollar
Argentina.ARS=Argentine Peso
Armenia.AMD=Armenian Dram
Aruba.AWG=Aruban Florin
Australia.AUD=Australian Dollar
Austria.EUR=European Euro
Azerbaijan.AZN=Azerbaijani Manat
Bahamas.BSD=Bahamian Dollar
Bahrain.BHD=Bahraini Dinar
Bangladesh.BDT=Bangladeshi Taka
Barbados.BBD=Barbadian Dollar
Belarus.BYR=Belarusian Ruble
Belgium.EUR=European Euro
Belize.BZD=Belize Dollar
Benin.XOF=West African CFA Franc

```