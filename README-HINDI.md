# AlgoTerminal Android v0.1

## APK kaise banega (computer bina, mobile se)
1. GitHub app/site par private repo banao: AlgoTerminal
2. Is zip ke andar wali saari files repo me upload karo (zip nahi, andar ki files)
3. Repo ke Actions tab me "Build AlgoTerminal APK" chalega, 3-5 minute lagega
4. Khatam hone par neeche Artifacts me `AlgoTerminal-v0.1-debug-apk` milega, download karo
5. Us zip ke andar app-debug.apk hai, mobile me install karo (unknown app permission dena padega)

## Pehli baar app khulne par
App AlgoTerminal ka link mangega. Chat me diye gaye app ko kholo, upar Share control se link copy karke yahan paste karo. Ek baar save hoga, phir har baar seedha app khulega.
Link badalna ho to app data clear karo.

## Is v0.1 me kya hai
- Full-screen AlgoTerminal (Watchlist, Chart, Robots, User, Menu)
- Upar patli robot tabs, max 5 chart
- Foreground Service: bot ON par notification ke saath background me chalta rahega
- Battery optimization band karne ki permission mangega, Allow karna
- Internet, wake lock permission

## Test checklist
1. Install aur open
2. Chart live price badal raha hai?
3. Watchlist se Gold/BTC khul raha hai?
4. Demo trade lag raha hai?
5. Robot Add to Chart, upar tab bani?
6. Menu > API Settings dikh raha hai? (key abhi mat dalna, pehle demo test)
7. App background me dalke 10 minute baad dekho, bot tab/P-L update hua?
