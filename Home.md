* [Kóðinn fyrir master Arduino](https://github.com/SiggiMatti/VESM2-Lokaverkefni/blob/master/master-lokaverkefni-vesm2.ino)
* [Kóðinn fyrir slave Arduino](https://github.com/SiggiMatti/VESM2-Lokaverkefni/blob/master/slave-lokaverkefni-vesm2.ino)
* [Tinkercad teikning af rásunum](https://www.tinkercad.com/things/0nuK6xhTp65-lokaverkefni-vesm2)
* [Uppsetning í Tinkercad fyrir bílinn fyrir prentun](https://www.tinkercad.com/things/h4QYU6cZbOC-fjarstyrdur-bill)
* [Uppsetning í Tinkercad fyrir fjarstýringuna fyrir prentun](https://www.tinkercad.com/things/h1d25jVbiMn-fjarstyring-fyrir-fjarstyrdan-bil)
* [Uppsetning bíls og fjarstýringar með íhlutum, ekki fyrir prentun](https://www.tinkercad.com/things/g7tEtjnHywC-lokaverkefni-vesm2)

### 4/22/2020
Byrjaði að láta fjóra takka sem að senda 1,2,3 eða 4 og ég sendi þau númer frá master til slave. Eftir því hvaða númer er sent þá veit slave-inn hvaða átt hann á að fara í t.d. er 1 = hægri, 4 = áfram. Ég tengi líka LCD display-inn svo hann sé tilbúinn.
### 4/25/2020
Ég tengi einn DC mótor með L293D chip-inu.
### 4/27/2020
Ég tengi annan DC mótor við sama L293D chip-ið og geri kóða svo að ef þú ýtir áfram þá fara DC mótorarnir áfram og ef þú ýtir afturábak þá fara DC mótorarnir afturábak. Ég tengdi líka ultrasonic sensor og lét hann virka en þegar að ég reyndi að senda upplýsingarnar frá honum til master aruino-ins til þess að sýna það á skjánum þá virkaði það ekki.
### 4/28/2020
Það gekk upp að senda upplýsingar frá slave-inum til master-ins svo núna get ég sýnt hversu marga sentimetra hlutur er frá ultrasonic sensorinum á LCD skjánum. Ég byrja líka að tengja servo motorana og næ að láta þá báða virka svo núna geturðu beygt til hægri eða vinstri.
### 5/1/2020
Byrja að setja upp 3d hönnunina fyrir bílinn. Ég byrja að setja upp Arduino-inn, breadboard-ið og servo motorana því að þeir eru einu partarnir sem að eru í 3d design í tinkercad, hitt þarf ég bara að mæla sjálfur. Ég bjó til servo motor með því að mæla hann í arduino kit-inu mínu og gerði hann í tinkercad til að auðvelda mér mælingar vinnu.
### 5/4/2020
Ég byrja að hugsa hvernig besta leiðin til þess að hanna bílinn er og ég byrja á að gera hýsingu fyrir fjarstýringuna. Ég geri hýsinguna fyrir fjarstýringuna með því að láta arduino-inn fyrir ofan breadboardið og arduinoinn er með lok en ekki breadboard-ið því að það mundi gera það flókið að tengja hlutina fyrir fjarstýringuna á breadboard-ið því að það eru bara alltof mikið af stöðum sem að þú getur tengt í breadboardið heldur en arduino sem hefur tvær línur af röðuðum pinnum. Ég kláraði að hanna fjarstýringuna fyrir bílinn en hún er svolítið stór að mínu mati en hún þarf eiginlega að vera það því hún er með breadboard og arduino. 
### 5/5/2020
Ég er ekki sérfræðingur á hvernig bílar virka en hugmyndin mín er að nota servo motorana með því að festa þá framan við bílinn og tnengja einhverskonar stöng eða snúru við sitthvorn endann á servo motorinum og tengi það síðan við dekkið. Ég læt líka ultrasonic sensorinn fremst á bílinn hjá servo mótorunum og geri gat fyrir snúrurnar á servo motorunum og pinnana á ultrasonic sensorinum. Geri líka tilbúið smá fyrir DC motorana en ég mun klára það á morgun og þá ætti ég að verða búinn með 3d hönnunina.
### 5/6/2020
Ég held DC móturunum á sýnum stað með því að gera smá hylki kringum þá sem að er gert úr tveimur veggjum sem lokar DC mótorinn með því að hafa brekku sem er 45 gráður. Servo motorarnir haldast líka á bílnum með snúrunni sinni sem fer í gegnum holu í bílnum. Á milli DC mótoranna kemur líka 9V batteríið. Ég veit ekki alveg hversu þungt batteríið verður með mótorunum en ég held að bíllinn er nógu langur svo að hann heldur jafnvægi en ef batteríið er of þungt þá er bara hægt að láta það ofan á arduinoinn sem að ætti að gefa bílnum meira jafnvægi. Ég bætti við smá hylki fyrir batterí á fjarstýringunni og lét það hliðina á breeadboardinu svo að lcd skjárinn sem fer fyrir utan breadboardið hefur eitthvað á móti sér til að halda í og þú getur tengt batteríið beint við arduinoinn því það er hliðina á tengingunni. Hjá servo motornunum geri ég engar tengingar við dekk því að ég veit ekki hvernig tengingin er við dekkið og ég þarf eiginlega að vita það svo ég geti gert réttar mælingar en núna hef ég enga tenignu við dekk en get auðveldlega bætt því við þegar að ég veit hvaða dekk þetta mun festast við.