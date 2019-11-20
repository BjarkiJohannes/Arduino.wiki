#  **5.1**

**i.** Hverju myndi það breyta ef við myndum tengja viðnám í 5V í staðinn fyrir jörð (GND)?

Svar: Þá er enginn jörð tengd við peruna og þá er ekki hægt að kveikja á henni.

**ii.** Afhverju þarf pinni 2 að vera tengdur við jörð?

Svar: pinni 2 er tengdur í jörð af því að hann er ingangur

**iii.** Breyttu kóðanum þannig að með að ýta á takkann þá ser slökkt á LED ljósi sem myndi annars lýsa stöðugt.

Svar: [code link](https://github.com/BjarkiJohannes/BjarkiJohannes.github.io/blob/master/pushbutton_digital_input_1.ino)

#  5.2
**i.** Analog to Digital Converter (ADC) er mjög gagnlegur hlutur sem breytir analog spennu á pinna í stafrænt númer. ADC geta verið mjög mismunandi milli örstýringar. ADC á Arduino er 10 bita ADC sem þýðir að það getur greint 1.024 (2 ^ 10) stök analog stig.
**ii.** maður mun líklegast sjá ADC gildi mjög nálægt 1023 (eða 5V sem er binary 1) eða mjög nálægt 0 (eða 0V sem er tvöfaldur 0).

 # 5.3
**i.** Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?
Svar:

Stillir gagnahraðann í bitum á sekúndu (baud) fyrir gagnaflutning. Til að hafa samskipti við Serial Monitor skaltu gæta þess að nota eitt af baudhraðunum sem taldir eru upp í valmyndinni neðst í hægra horninu á skjánum. Þú getur samt tilgreint aðra tíðni - til dæmis til að hafa samskipti yfir pinna 0 og 1 við íhlut sem krefst ákveðins baudhraða. 

9600 bitar á sekúndu er sjálfgefið fyrir Arduino og er fullkomlega fullnægjandi fyrir meirihluta notenda, en þú gætir breytt því í aðra hraða: Serial.begin (57600) myndi stilla Arduino til að senda á 57600 bita á sekúndu. Þú þarft að stilla hvaða hugbúnað sem þú notar á tölvuna þína (eins og raðskjárinn á Arduino IDE) á sama hraða til að sjá gögnin sem send eru.

# 5.4
**i.**   
það skrifar hliðstætt gildi (PWM-bylgju) í pinna. Hægt að nota til að kveikja á LED í mismunandi birtustig eða keyra mótor á ýmsum hraða. Eftir call til analogWrite () mun pinninn mynda stöðuga rétthyrnda bylgju af tiltekinni skylduferli þar til næsta call til analogWrite () (eða call til digitalRead () eða digitalWrite ()) á sama pinna.

duty cycle: milli 0 (alltaf slökkt) og 255 (alltaf á). Leyfðar data types: int.





