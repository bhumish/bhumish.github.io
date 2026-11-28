---
title: "A Fake mParivahan App: How a ₹1 Challan Scam Can Put Your Bank Account at Risk (Guj)"
date: 2026-11-28
draft: false
tags: ["security", "android", "fraud", "cyber-fraud", "India"]
categories: ["Security Research"]
description: "Reverse engineering a fake Indian RTO application to check how it empties its users' bank accounts."
---

# Fake mParivahan App: માત્ર ₹1ના Challan Scamથી તમારું Bank Account કેવી રીતે જોખમમાં આવી શકે છે?

છેલ્લા કેટલાક સમયથી ભારતમાં Digital Fraudના કિસ્સાઓમાં વધારો જોવા મળી રહ્યો છે. Fraudsters હવે લોકોને વધુ વિશ્વાસપાત્ર લાગે એવી રીતોથી ભોળવીને તેમના ફોનમાં malicious applications download કરાવે છે અને પછી તેનો ઉપયોગ કરીને banking details જેવી સંવેદનશીલ માહિતી ચોરી કરવાનો પ્રયાસ કરે છે.

મને તાજેતરમાં એક SMS મળ્યો હતો. તેમાં લખ્યું હતું કે મારી કાર પર કેટલાક pending traffic fines છે અને દંડ ભરવા માટે મારે official RTO mParivahan applicationનો ઉપયોગ કરવો પડશે.

પહેલી નજરે આ એક સામાન્ય traffic challan notification જેવો લાગ્યો. પરંતુ આ મેસેજમાં કંઈક એવું હતું જેના કારણે મને તેની તપાસ કરવાની ઉત્સુકતા થઈ. મેસેજને અવગણવાને બદલે, મેં વિચાર્યું કે કોઈ વ્યક્તિ તેમાં આપેલી સૂચનાઓનું પાલન કરે તો આગળ શું થઈ શકે તે તપાસવું જોઈએ.

આ લેખમાં હું તમને આ શંકાસ્પદ applicationના analysisની મારી journey વિશે જણાવીશ. આ application પાછળથી શું કરે છે અને તે કેવી રીતે કોઈ વ્યક્તિના bank accountને જોખમમાં મૂકી શકે છે, તે પણ સમજવાનો પ્રયાસ કરીશું.

## આ બધાની શરૂઆત pending traffic challanના SMSથી થઈ

મને મળેલો SMS આ રહ્યો:

{{< figure src="sms1.jpeg" alt="Image" align="center" >}}

આ મેસેજમાં એક websiteની link આપવામાં આવી હતી, જ્યાંથી APK file download કરવાની હતી. જેમને APK વિશે જાણ નથી તેમના માટે: APK એ Android phoneમાં application install કરવા માટે વપરાતું file format છે.

મેં આ linkને એક temporary Genymotion Android emulatorમાં ખોલી. Emulator એ એક isolated Android environment છે, જેમાં personal phone અથવા dataને જોખમમાં મૂક્યા વગર applicationની તપાસ કરી શકાય છે.

Websiteનો look અને layout Google Play Store જેવો જ લાગતો હતો. તેની design અને presentation એટલી convincing હતી કે સામાન્ય user પણ તેને official download page સમજી શકે.

મેં APK download કરીને install કરી. આ દરમિયાન Burp Suite અને Android Logcat ચાલુ રાખ્યાં, જેથી applicationની network activity અને ફોનમાં થતી તેની activities જોઈ શકાય. તેની અંદરની રચના અને શંકાસ્પદ functionality સમજવા માટે MobSF અને ChatGPTની મદદથી static analysis પણ કર્યું.

જે જાણવા મળ્યું તે માત્ર fake traffic challan payment page કરતાં ઘણું વધારે ચિંતાજનક હતું.

## OTP આપ્યા વગર પણ fraudsters પૈસા કેવી રીતે ચોરી શકે?

મોટાભાગના લોકો માને છે કે bank accountમાંથી પૈસા ત્યારે જ કપાઈ શકે, જ્યારે આપણે transaction approve કરવા માટે OTP દાખલ કરીએ.

પરંતુ digital fraud હંમેશા આ રીતે થતો નથી. Fraudsters પહેલા તમારી સંવેદનશીલ માહિતી મેળવી શકે છે અને તમારા ફોનના અલગ-અલગ featuresનો access મેળવી શકે છે. ત્યારબાદ આ માહિતીનો ઉપયોગ કરીને તેઓ આગળ બીજા પ્રકારના fraudનો પ્રયાસ કરી શકે છે.

ચાલો, આ application કેવી રીતે કામ કરે છે તે સમજીએ.

### Step 1: Fake applicationને અસલી જેવી દેખાડવી

સૌથી પહેલાં મારું ધ્યાન તેની download અને update interface પર ગયું.

સામાન્ય APK installation screen બતાવવાને બદલે, applicationએ Google Play Storeના application update page જેવું જ દેખાતું page બતાવ્યું.

{{< figure src="ui1.png" alt="Image" align="center" >}}

આ એક સરળ પરંતુ અસરકારક trick છે. લોકો Google Play Storeથી પરિચિત છે અને ત્યાંથી આવતી દેખાતી applications પર સામાન્ય રીતે વિશ્વાસ કરે છે.

તેની જ designની નકલ કરીને fraudsters userમાં ખોટો વિશ્વાસ ઊભો કરે છે, જેથી user વધુ તપાસ કર્યા વગર installationની પ્રક્રિયા આગળ વધારે.

પરંતુ આ screen પછી જ અસલી activity શરૂ થાય છે.

### Step 2: VPN connection માટે permission માંગવી

આગળ application userને VPN connection allow કરવા કહે છે.

{{< figure src="vpn.png" alt="Image" align="center" >}}

સામાન્ય રીતે VPN internet traffic પસાર થવા માટે એક secure route બનાવે છે. Internetનો ઉપયોગ કરતી વખતે connectionને સુરક્ષિત રાખવા VPNનો ઉપયોગ કરવામાં આવે છે.

પરંતુ જ્યારે કોઈ શંકાસ્પદ application પોતાનું VPN connection બનાવે, ત્યારે સાવચેત રહેવું જરૂરી છે.

તે કેવી રીતે બનાવવામાં આવ્યું છે તેના આધારે, application network trafficને પોતાની service મારફતે પસાર કરી શકે છે અને તે traffic વિશેની કેટલીક માહિતી જોઈ શકે છે. આનો અર્થ એવો નથી કે તે encrypted banking passwords વાંચી શકે છે અથવા દરેક secure connectionમાં ફેરફાર કરી શકે છે. પરંતુ ફોનની network activity સાથે interact કરવાની તેને એક વધારાની રીત મળી શકે છે.

મારા analysis દરમિયાન મેં જોયું કે આ applicationએ સફળતાપૂર્વક VPN connection establish કર્યું હતું.

જે applicationનો દાવો માત્ર vehicle challan details check કરવાનો હોય, તેમાં આવું VPN connection હોવું સ્વાભાવિક લાગતું નથી.

### Step 3: આ પ્રક્રિયા દરમિયાન બીજી application install કરવી

પ્રથમ stage પછી application બીજી application install કરવાની પ્રક્રિયા શરૂ કરે છે.

આ installationને વધુ વિશ્વાસપાત્ર દેખાડવા માટે આગળની screenમાં government સાથે સંકળાયેલી ઓળખનો ઉપયોગ કરવામાં આવ્યો છે. તેમાં ભારતનો તિરંગો અને *Digital India*, *Government of India*, *Ministry of Road Transport and Highways* તથા *NIC* જેવા નામો દર્શાવવામાં આવે છે.

{{< figure src="ui.png" alt="Image" align="center" >}}

આ trickનો આ એક મહત્વનો ભાગ છે. Userને એવું લાગે છે કે તે કોઈ official government application install અથવા update કરી રહ્યો છે.

પરંતુ મેં જે APKનું analysis કર્યું તેમાં official mParivahan applicationનો package identifier વપરાતો નથી. તેના બદલે તે એકદમ અલગ application install કરે છે.

એટલે કે, પહેલી application મૂળભૂત રીતે બીજી application install કરવાનું કામ કરે છે.

### Step 4: એવી permission જે તરત જ શંકા ઊભી કરવી જોઈએ

Installation દરમિયાન application userને unknown applications install કરવાની permission આપવા કહે છે.

{{< figure src="unknown-app.png" alt="Image" align="center" >}}

આ આખી પ્રક્રિયાનો સૌથી મહત્વનો warning sign છે.

Android સામાન્ય રીતે usersને Google Play Store જેવા trusted sourcesમાંથી applications install કરવા પ્રોત્સાહિત કરે છે. Website અથવા messaging link મારફતે download કરેલી applicationsને અલગ રીતે handle કરવામાં આવે છે.

જ્યારે તમે કોઈ applicationને unknown apps install કરવાની મંજૂરી આપો છો, ત્યારે તમે તેને Play Storeની બહારથી મેળવેલી APK files install કરવાની શરૂઆત કરવાની છૂટ આપો છો.

આ permissionથી Androidની દરેક security feature બંધ થઈ જતી નથી, પરંતુ untrusted sourceમાંથી application install કરવાની મંજૂરી મળવાથી સુરક્ષાનું એક મહત્વનું સ્તર નબળું પડે છે.

જે applicationનો દાવો vehicle challan information આપવાનો હોય, તેને આવી permissionની જરૂર શા માટે પડે તે સમજવું મુશ્કેલ છે.

**મારી સલાહ: કોઈ website અથવા application કહે એટલે unknown applications install કરવાની permission ક્યારેય enable ન કરશો. પહેલાં તપાસો કે આ permission શા માટે જરૂરી છે.**

Installationની પ્રક્રિયા પૂરી થયા પછી બીજી application ફોનમાં દેખાય છે.

{{< figure src="second-app.png" alt="Image" align="center" >}}

અહીંથી મામલો વધુ ગંભીર બને છે.

## તમે આ permissions આપો પછી શું થાય છે?

બીજી application તમારા ફોનના અલગ-અલગ featuresનો access માંગવાનું શરૂ કરે છે.

કેટલીક permissions અલગથી જોતા સામાન્ય લાગી શકે. પરંતુ આ બધી permissionsને સાથે રાખીને જોઈએ ત્યારે ચિત્ર ઘણું અલગ દેખાય છે.

### Step 5: તમારા SMS messagesનો access

Application જે permissions માંગે છે તેમાં SMS મોકલવા અને SMS વાંચવાની permission પણ સામેલ છે.

{{< figure src="send-view-sms.png" alt="Image" align="center" >}}

જરા વિચારો કે તમને SMS દ્વારા કેવા પ્રકારની માહિતી મળતી હોય છે.

તમારા ફોનમાં નીચે મુજબના messages આવી શકે છે:

- Banking OTPs.
- UPI registration અને verification messages.
- Transaction notifications.
- Password reset codes.
- પૈસા ઉપાડવા અને payment સંબંધિત alerts.

જ્યારે તમે કોઈ applicationને SMS વાંચવા અને પ્રાપ્ત કરવાની permission આપો છો, ત્યારે તે permissionના દાયરામાં આવતા messages સુધી તે પહોંચી શકે છે. SMS મોકલવાની permission તેને તમારા deviceમાંથી messages મોકલવાની ક્ષમતા પણ આપે છે.

હવે વિચારો કે આ access કોઈ fraudsterના હાથમાં હોય તો શું થઈ શકે.

તે incoming verification messages પર નજર રાખી શકે છે અને તમારા accounts સામે આગળના હુમલાનો પ્રયાસ કરવામાં મદદરૂપ થઈ શકે તેવી માહિતી એકત્રિત કરી શકે છે.

ઉદાહરણ તરીકે, SMS દ્વારા મળેલો OTP એવી application જોઈ શકે છે જેને જરૂરી SMS access આપવામાં આવ્યો હોય.

આ જ કારણ છે કે અજાણી application install કરવી અને તેને SMS permissions આપવી ખૂબ જોખમી બની શકે છે.

### Step 6: ફોનની માહિતી અને calling functionalityનો access

આગળની permissions તમારા ફોન અને calling functionality સાથે સંબંધિત છે.

{{< figure src="phone-manage.png" alt="Image" align="center" >}}

Application તમારા ફોન વિશેની કેટલીક માહિતી મેળવવા અને calls શરૂ કરવાની permission માંગે છે.

જે applicationનો દાવો traffic challan check કરવાનો છે, તેને આવી માહિતીની જરૂર શા માટે હોવી જોઈએ?

Vehicle challan status check કરવા અને phone સંબંધિત માહિતી મેળવવા અથવા calls શરૂ કરવા વચ્ચે કોઈ સ્પષ્ટ સંબંધ નથી.

આ permissionsથી કેટલીક telephony details બહાર આવી શકે છે અને એવી વધારાની functionality મળે છે જેનો દુરુપયોગ થઈ શકે છે.

ઉદાહરણ તરીકે, આવી માહિતીથી fraudstersને device અને તેના mobile connection વિશે સમજવામાં મદદ મળી શકે છે. Calls શરૂ કરવાની ક્ષમતાનો પણ દુરુપયોગ થઈ શકે છે.

અહીં એક વાત સમજવી જરૂરી છે: આ permission મળવાથી application આપમેળે incoming bank callsનો જવાબ આપી શકતી નથી અથવા તમારા વતી transaction approve કરી શકતી નથી. જોકે, અન્ય પ્રકારના access સાથે મળીને આ overall risk વધારે છે.

### Step 7: Notifications વાંચવી અને backgroundમાં ચાલુ રહેવું

આગળની permission ખાસ ચિંતાજનક છે.

{{< figure src="notif.png" alt="Image" align="center" >}}

Application notification-listener access માંગે છે.

સરળ ભાષામાં કહીએ તો, આ accessથી application તમારા ફોનમાં બીજી applications દ્વારા મોકલવામાં આવતી notifications પર નજર રાખી શકે છે.

તમે રોજ મળતી notifications વિશે વિચારો. તમારી banking application transaction alerts, payment confirmations અને બીજી સંવેદનશીલ માહિતી બતાવી શકે છે. Messaging applicationsમાં private messagesના previews દેખાઈ શકે છે અને બીજી services account verificationની વિગતો બતાવી શકે છે.

Notification-listener access ધરાવતી application આ notificationsમાં રહેલી માહિતી વાંચી શકે છે.

આ applicationમાં background functionality પણ છે, જેના કારણે તમે તેનો સીધો ઉપયોગ ન કરતા હો ત્યારે પણ તેની કેટલીક services ચાલુ રહી શકે છે.

{{< figure src="bg-run.png" alt="Image" align="center" >}}

આ શા માટે મહત્વનું છે?

ધારો કે તમે આ application install કરી અને પછી તેને બંધ કરી દીધી. હવે તમે તેની screen જોઈ રહ્યા નથી, એટલે તમને લાગે કે કંઈ થઈ રહ્યું નહીં હોય.

પરંતુ તેની કેટલીક services backgroundમાં ચાલુ રહી શકે છે.

SMS access અને notification monitoring સાથે મળીને આ applicationને તમે બીજી applications વાપરતા હો અથવા ફોન બાજુ પર મૂકી દીધો હોય ત્યારે પણ સંવેદનશીલ માહિતી એકત્રિત કરવાની તક મળી શકે છે.

આ background activities fraudster માટે ઉપયોગી રહે તે માટે fake mParivahan screen ખુલ્લી રાખવાની જરૂર નથી.

આ applicationને ખાસ જોખમી બનાવતી બાબત આ જ છે: **તમારી માહિતી જોખમમાં મૂકી શકે તેવી activity ત્યારે પણ ચાલુ રહી શકે છે જ્યારે તમે application સાથે સીધો interaction કરતા ન હો.**

## તેઓ તમારા UPI અને card details કેવી રીતે મેળવે છે?

અત્યાર સુધી આપણે application દ્વારા માંગવામાં આવતી permissions જોઈ. પરંતુ જ્યારે victim ખરેખર application ખોલે છે ત્યારે શું થાય છે?

અહીંથી fraud વધુ વિશ્વાસપાત્ર દેખાવા લાગે છે.

માગવામાં આવેલી permissions આપ્યા પછી application એવી screen બતાવે છે જેમાં તમે તમારા vehicleનો challan status check કરી શકો એવું લાગે છે.

તમે તમારો mobile number અને vehicle registration number દાખલ કરો છો.

ત્યારબાદ application vehicle ownership verify કરવા માટે માત્ર ₹1ની payment કરવાનું કહે છે.

{{< figure src="app1.png" alt="Image" align="center" >}}

{{< figure src="app2.png" alt="Image" align="center" >}}

₹1ની payment સામાન્ય રીતે શંકા ઊભી કરતી નથી. મોટાભાગના લોકો તેને નાની verification fee સમજીને વધુ વિચાર કર્યા વગર આગળ વધે.

પરંતુ applicationનો અસલી હેતુ ₹1 મેળવવાનો નથી. હેતુ તમારી payment information મેળવવાનો છે.

### Step 8: Fake payment screen

₹1 ચૂકવવા માટે સંમતિ આપ્યા પછી application તમને payment optionsની screen પર લઈ જાય છે.

{{< figure src="app3.png" alt="Image" align="center" >}}

ત્યારબાદ તમને UPI અથવા debit/credit card દ્વારા payment કરવાનો વિકલ્પ આપવામાં આવે છે.

તમે UPI પસંદ કરો ત્યારે શું થાય છે તે જોઈએ.

### Step 9: તમારો UPI PIN મેળવવાનો પ્રયાસ

UPI પસંદ કર્યા પછી application તમને UPI PIN દાખલ કરવા માટે screen બતાવે છે.

{{< figure src="upi1.png" alt="Image" align="center" >}}

પહેલી નજરે આ screen વિશ્વાસપાત્ર લાગે છે. Amount માત્ર ₹1 છે અને receiverનું નામ mParivahan - MoRTH દેખાય છે.

Application install કરવાનું જે કારણ બતાવવામાં આવ્યું હતું તેની સાથે આ બધું મેળ ખાતું લાગે છે.

પરંતુ અહીં એક ખૂબ મહત્વનો તફાવત છે.

તમે એવી application દ્વારા બતાવવામાં આવેલી payment screen સાથે interaction કરી રહ્યા છો જેમાં અગાઉથી જ અનેક શંકાસ્પદ લક્ષણો જોવા મળ્યાં છે.

UPI PIN અત્યંત સંવેદનશીલ માહિતી છે. તમારા bank accountમાંથી payment approve કરવા માટે આ ગુપ્ત PIN વપરાય છે.

તમારે UPI PIN માત્ર trusted UPI applicationના genuine payment-authorisation interfaceમાં જ દાખલ કરવો જોઈએ. અજાણી APK દ્વારા બતાવવામાં આવેલા કોઈ અજાણ્યા form અથવા screenમાં ક્યારેય નહીં.

PIN દાખલ કર્યા પછી application payment failed હોવાનો message બતાવે છે.

{{< figure src="upi2.png" alt="Image" align="center" >}}

આ છેતરપિંડીનો બીજો એક ચાલાક ભાગ છે.

તમને લાગે છે કે payment થયું નથી. Accountમાંથી પૈસા કપાયા નથી એવું દેખાતાં તમે માની લો છો કે કંઈ નુકસાન થયું નથી.

પરંતુ payment failedનો message દેખાય એટલે તમે દાખલ કરેલી માહિતી સુરક્ષિત રહી છે તેની ખાતરી થતી નથી.

### Step 10: પાછળથી શું થાય છે?

અહીં મારા analysis દરમિયાન capture થયેલો network traffic ખાસ મહત્વનો બને છે.

{{< figure src="upi3.png" alt="Image" align="center" >}}

Captured activity દર્શાવે છે કે fake payment process દરમિયાન દાખલ કરવામાં આવેલી માહિતી application સાથે સંકળાયેલા remote endpoint પર મોકલવામાં આવે છે.

Fake payment screenનો અસલી હેતુ આ જ છે: સાચી ₹1 challan payment પૂર્ણ કરવાને બદલે સંવેદનશીલ payment information એકત્રિત કરવી.

કોઈ વ્યક્તિનો mobile number અને UPI PIN મેળવીને fraudsters આ માહિતીનો ઉપયોગ આગળના હુમલાઓમાં કરી શકે છે.

જોકે, એક વાત સમજવી જરૂરી છે: માત્ર UPI PIN જાણવાથી કોઈ વ્યક્તિને bank account પર આપમેળે સંપૂર્ણ access મળી જતો નથી. UPI applications device registration અને અન્ય security checksનો પણ ઉપયોગ કરે છે.

તેમ છતાં, ચોરાયેલી માહિતી fraudના આગળના પ્રયાસોને વધુ સરળ બનાવી શકે છે, ખાસ કરીને જ્યારે fraudstersને SMS messages અને notificationsનો access પણ મળ્યો હોય.

### Step 11: તમે card payment પસંદ કરો તો?

તમને એવું લાગી શકે કે UPI payment fail થઈ, તો હવે debit અથવા credit cardથી payment કરવાનો પ્રયાસ કરવો જોઈએ.

Application આ વિકલ્પ પણ આપે છે.

{{< figure src="card-screen.png" alt="Image" align="center" >}}

તમે cardની વિગતો દાખલ કરો ત્યારબાદ application તેના fake payment interface દ્વારા આ વિગતો મેળવી શકે છે.

આ પ્રક્રિયા સાથે સંકળાયેલી captured activityમાં પણ દાખલ કરેલી માહિતી remote location પર મોકલાતી જોવા મળે છે.

{{< figure src="card2.png" alt="Image" align="center" >}}

ફરી એકવાર transaction fail થાય છે.

Userને આ કોઈ temporary payment problem જેવી લાગી શકે છે. તમે કદાચ application બંધ કરીને તમારા રોજિંદા કામમાં લાગી જાઓ.

પરંતુ ત્યાં સુધીમાં તમારી સંવેદનશીલ માહિતી એકત્રિત થઈ ગઈ હોઈ શકે છે.

## તે સમયે OTP આપ્યા વગર fraud કેવી રીતે થઈ શકે?

હવે આખી પ્રક્રિયાના બધા ભાગોને એકસાથે સમજીએ.

આ application એકસાથે અનેક tricksનો ઉપયોગ કરે છે:

1. તમારો વિશ્વાસ મેળવવા માટે તે જાણીતી government applicationની નકલ કરે છે.
2. તે બીજી application install કરે છે, જે ફોનના સંવેદનશીલ featuresનો access માંગે છે.
3. તે SMS permissions મેળવે છે, જેના કારણે OTPs અને અન્ય verification messages જોખમમાં આવી શકે છે.
4. તે notification monitoring enable કરે છે, જેના કારણે banking અને payment notificationsની માહિતી બહાર આવી શકે છે.
5. Payment information મેળવવા માટે તે fake UPI અને card payment screens બતાવે છે.
6. તે external server સાથે communication કરવાનો પ્રયાસ કરે છે.

અહીં મહત્વની વાત એ છે કે fraud થવા માટે શરૂઆતની ₹1 payment દરમિયાન જ પૈસા કપાવાની જરૂર નથી.

Payment screen માત્ર તમારી માહિતી એકત્રિત કરવાની રીત હોઈ શકે છે. ત્યારબાદ fraudsters આ માહિતીનો ઉપયોગ, અન્ય રીતે મેળવેલા access અથવા techniques સાથે મળીને, આગળ financial fraud કરવાનો પ્રયાસ કરવા માટે કરી શકે છે.

તેઓ એવી ક્ષણની રાહ જોઈ શકે છે જ્યારે તમને ફોનમાં શું થઈ રહ્યું છે તે ધ્યાનમાં આવવાની શક્યતા ઓછી હોય: જેમ કે તમે ઊંઘતા હો, officeમાં વ્યસ્ત હો અથવા ફોન પર ધ્યાન ન આપતા હો.

જોકે, આ permissions મળી એટલે application દરેક banking અથવા UPI security mechanismને bypass કરી શકે છે એવું આપમેળે થતું નથી. Financial fraud સફળ થવો attackers પાસે રહેલા વધારાના access અને તેઓ આગળ કયા steps લઈ શકે છે તેના પર આધાર રાખે છે.

આ applicationને જોખમી બનાવે છે તે છે: તે જે માહિતી મેળવવાનો પ્રયાસ કરે છે અને device પર તેને જે access મળે છે, તે બંનેનું combination.

Victimને કંઈક ખોટું થયું છે તેની ખબર પડે ત્યાં સુધીમાં તેની સંવેદનશીલ માહિતી fraudsters સુધી પહોંચી ગઈ હોઈ શકે છે.

## આ સમગ્ર ઘટનામાંથી આપણે શું શીખવું જોઈએ?

આ investigation એક મહત્વનો પાઠ શીખવે છે: **કોઈ mobile application માત્ર અસલી જેવી દેખાય છે એટલે તેના પર વિશ્વાસ કરવો જોઈએ નહીં.**

Fake application official government serviceની designની નકલ કરી શકે છે, જાણીતા logos વાપરી શકે છે અને વિશ્વાસપાત્ર payment screens બતાવી શકે છે.

કોઈપણ application install કરતાં પહેલાં, ખાસ કરીને banking, payments, government services અથવા traffic challans સાથે સંકળાયેલી application હોય ત્યારે, તેનો publisher અને download source verify કરવા થોડો સમય કાઢો.

કેટલીક સરળ સાવચેતી મોટો ફરક પાડી શકે છે:

- Applications માત્ર trusted અને official sourcesમાંથી જ download કરો.
- Application install કરતાં પહેલાં તેના developer અથવા publisherની ખાતરી કરો.
- કોઈ applicationને SMS, notification અથવા અન્ય sensitive permissions શા માટે જોઈએ છે તે સમજ્યા વગર મંજૂરી ન આપો.
- Untrusted app અથવા website માટે unknown applications install કરવાની permission enable ન કરો.
- અજાણી application દ્વારા બતાવવામાં આવેલી screenમાં ક્યારેય UPI PIN દાખલ ન કરો.
- અણધાર્યા challan payment messages અને શંકાસ્પદ linksથી સાવચેત રહો.

mParivahan માટે હંમેશા ખાતરી કરો કે તમે National Informatics Centre દ્વારા પ્રકાશિત genuine application જ download કરી રહ્યા છો.

₹1ની payment નાની અને harmless લાગી શકે છે, પરંતુ ખોટી application પર વિશ્વાસ કરવાની કિંમત ઘણી મોટી હોઈ શકે છે.

**આ investigationનો સૌથી મોટો પાઠ સરળ છે: fraudstersને હંમેશા transaction દરમિયાન તમારી પાસેથી OTP લેવાની જરૂર પડતી નથી. કેટલીકવાર તેઓ પહેલાં તમારી પાસે ખોટી application install કરાવે છે અને પછી તમારા ફોનનો access મેળવી લે છે.**
