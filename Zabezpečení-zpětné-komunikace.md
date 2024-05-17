# Zabezpečení zpětné komunikace

## Zabezpečení předávaných notifikací

Obsah notifikací zasílaných partnerskému e-shopu je chráněn proti změně informací či falšování ze strany možného útočníka přidáním kontrolního součtu zkonstruovaného z obsahu zprávy a *tajného klíče*, který není obsahem zprávy. 

### Jak to konkrétně funguje 

Šifrují se tyto atributy: číslo žádosti (`applicationId`), stav žádosti (`applicationStatus`),číslo objednávky (`orderNumber`), stav objednávky (`orderStatus`) a akontace (downpayment)  . Všechny atributy se sestaví do řetězce `‘#applicationId:#applicationStatus:#orderNumber:#orderStatus:#downPayment‘` (parametry jsou odděleny dvojtečkou). Řetězec je následně zašifrován hašovací funkcí HMAC za použití algoritmu SHA512 a `tajného klíče` a v této podobě přiřazen do těla zprávy jako atribut `checkSum`

> Aktuálně platný ***tajný klíč*** na testovacím prostředí pro danou testovací prodejnu naleznete [zde](https://github.com/homecreditcz/Payment-Gateway/wiki/Testovac%C3%AD-prost%C5%99ed%C3%AD)

> ***Tajný klíč*** pro produkční prostředí byste měli obdržet od zodpovědné osoby z HC na jedné z úvodních schůzek na téma integrace naší platební metody.

### Příklad 
- podepsaná žádost deb97dbd-cd18-4648-bc9d-f5d74f1d0776 s objednávkou číslo: `018884`
- tajný klíč: `n#z?9:;a%&(\*er2`  
- řetězec pro zahashování bude následující: `deb97dbd-cd18-4648-bc9d-f5d74f1d0776:CONFIRMED:018884:TO_SHIP:0`
- výsledný kontrolní součet pak bude: `03c29883c8e2b1b4333296c0ac06e970764dc45b127cbf95ee4bc8fce9e889816dded42dd7da8404fa11bf44528596cea0e692eec35539f64cf535303c6536bb`

## Zabezpečení informací předávaných při přesměrování klienta zpět na partnerské stránky

Při přesměrování klienta po dokončení procesu zpět na partnerské stránky eshopu do odkazu také přidáváme některé údaje, které eshop může použít. Opět, k zabezpečení autenticity předávaných informací je do těla odkazu přidá kontrolní součet. Pro jeho konstrukci je použit stejný mechanismus, jako pro konstrukci kontrolního součtu pro notifikace.