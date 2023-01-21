# Popis a souvislosti architektury
Dokumentovaná architektura je založená pro prodejní portál vstupenek na koncerty s velkými počty akcí a velkým objemem vstupenek. 
 
Architektura vyobrazuje systém poskytující dynamické řešení pro prodej zmíněných vstupenek za pomocí architektonického stylu „microservices“. 

Architektura microservices poskytuje řešení na vysoké množství requestů pomocí rozdělení hlavních komponent systému do několika služeb, které jsou samostatně lépe udržovatelné a škálovatelné. 

Prodej vstupenek se řeší výhradně přes webovou aplikaci Ticket PRO e-shop, vstupenky podnik netiskne, nicméně pouze dodává v podobě emailové přílohy. Reklamace e-shop neřeší, neboť slouží pouze jako distributor, nikoliv majitel zprostředkovaných vstupenek.
# Kontext
Nad rámec zaopatření tisíce souběžných uživatelů, čelí systém mnohdy i nárazům až 10 000 uživatelů za sekundu, které jsou zapříčiněny zejména uveřejněním nových vstupenek na vystoupení. 

Pro business účely je v případě velké návštěvnosti důležité udržet dostupnost a reaktivitu webových stránek a vůbec celého systému.
# Systémový přehled
## Katalog komponent

**E-shop web aplikace**

Webová aplikace se skládá z následujících modulů 
- Autentizace 
- Nástroje uživatele 
- Přehled a vyhledání produktů 
- Košík

**Administrační aplikace**

Administrační aplikace se skládá z následujících modulů 
- Autentizace 
- Administrační panel 
- Správa nabízených produktů 

**Služba sign-on**

- Komunikuje s webovými aplikacemi na úrovni přihlášení uživatele do webového prostředí 
- Komunikuje se službou emailer na úrovni komunikace s uživatelem 
- Řeší jednorázové přihlašovací tokeny, trvalé přihlášení a oauth autentizaci 
- Poskytuje autorizační tokeny při přihlášení, či prodloužení přihlášené session 
- Řeší reset zapomenutého hesla, či pouhou změnu

**Služba emailer**

- Externí služba 
- Poskytuje automatizované odeslání emailu 
- Vrací informaci o úspěšnosti dodání požadovaného emailu 

**Služba zpracování objednávek**

- Komunikuje s webovou aplikací e-shopu na úrovni zpracování zadané objednávky 
- Komunikuje se službou aktualizace volných vstupenek

**Služba aktualizace volných vstupenek**

- Komunikuje se zbylými komponenty

**Služba souběžných rezervací**

- Komunikuje se službou zpracování objednávek a službou aktualizace volných vstupenek 
- Souběžné requesty řeší způsobem fronty (FIFO), optimistic locking

## Funkcionalita
**Požadavky**

viz [Požadavky](https://github.com/klaudiahr/4IT575-SmP-TicketPRO/wiki#po%C5%BEadavky) - požadavky vyplývají ze zadání a jsou sdíleny napříč celou semestrální prací

### TicketPRO E-SHOP – Use Case diagram

- UC1: Uživatel může navštívit TicketPRO e-shop a prohlídnout si nabídku vstupenek 

- UC2: Uživatel si může vybranou položku přidat do košíku 

- UC3: Uživatel může potvrdit objednávku odesláním formuláře košíku 

- UC4: Uživatel se může přihlásit/odhlásit 

- UC5: Uživatel si může personalizovat nastavení svého účtu 

### TicketPRO ADMINISTRACE – Use Case diagram
- UC1: Uživatel se může přihlásit/odhlásit do/z administrativní aplikace pro web TicketPRO e-shop 

- UC2: Uživatel si může zobrazit momentální přehled nabízených produktů 

- UC3: Uživatel může přidat/editovat/smazat produkty 

- UC4: Uživatel si může zobrazit statistiky prodaných produktů 

- UC5: Uživatel si může personalizovat nastavení svého účtu

## Diagram nasazení komponent