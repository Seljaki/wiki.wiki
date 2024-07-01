# 1. Project Summary 
## 1.1 Purpose of the Project
### Definition of Purpose
   The purpose of this project is to develop a system for farmers to keep track of the fields 
   they work on, whether for themselves or for others. This includes logging the use of machines,
   recording their services, managing invoices for work done for other people and even providing 
   useful income graphs to identify profit and costs easier.

### User Groups and Their Needs
Farmers:
* Need to log the fields they have worked on.
* Need to track the use and service of their machines.
* Want to generate and manage invoices for jobs done for others.
* Want to see income graphs 


# 2. Solution Description
## 2.1 Solution


### Definition of the Approach
The web application will provide an easy-to-use interface for farmers to log their daily activities,
including the fields worked on, the machines used, and the services performed on those machines.
It will also include features for generating invoices for work done for other people, tracking
payment statuses and showing income graphs.

# 3. Functional Requirements
## 3.1 Key Functionalities
### Functionality 1: Field logging 
* Description: Allows farmers to log information about fields.
* Requirements:
   * Farmers can select a field from the map.
   * Input a fields title and description.
   * Save the logged information for future reference.
### Functionality 2: Creating and managing invoices
* Description: Allows farmers to create an invoice.
* Requirements:
    * Farmers can create a new invoice by inputting a title, description, picking a client and issuer.
    * Can manage the invoices by editing or deleting them
    * Save the invoices for future reference.
### Functionality 3: Viewing invoices
* Description: Allows farmers to view an invoice and its details.
* Requirements:
    * Farmers can view an invoice.
    * Can see all the invoice details.
    * Can see what were the costs, machines used and fields worked on.
    * Can add said costs, machines and fields to the invoice list.
### Functionality 4: Adding machines
* Description: Allows farmers to log their machines.
* Requirements:
    * Farmers can add a new machine by inputting its title, service dates, hours, and type of machine.
    * Can edit and delete machine data.
    * Can view a machines services
    * Save the logged information for future reference.
### Functionality 5: Creating and managing a machines services
* Description: Allows farmers to log services.
* Requirements:
    * Farmers can create a new service by inputting a title, note, hours and price.
    * Can manage the services by editing or deleting them
    * Save the services for future reference.

## 3.2 System Requirements
### Hardware:
Any modern computer capable of running a web browser.
### Software Environment: 
The system will be a web application, compatible with modern web browsers (e.g., Chrome, Firefox, Safari).

# Primeri Uporabe

### 1. Odpiranje računov

### Kaj uporabnik želi narediti?
Odpreti račun določeni stranki.

### Koraki izvedbe:
1. Prijava v sistem.
2. Izbrati "Dodaj račun" in vpisati podatke o računu.
3. Izbrati stranko.
4. Potrditi vnos računa.

### Rezultat
Odprt račun, naslovljen na željeno stranko, kateremu lahko dodajamo storitve.


### 2. Dodajanje možnih služb

### Kaj uporabnik želi narediti?
Uporabnik želi odati svojo službo med možne storitve.

### Koraki izvedbe:
1. Prijava v sistem.
2. Izbrati "Službe" in "Dodaj Službo".
3. Vnos želenih informacij o svoji službi
4. Potrditi vnos svoje službe

### Rezultat
Služba, katero sedaj lahko izberemo in dodamo k računu.

### 3. Dodajanje služb v odprt račun

### Kaj uporabnik želi narediti?
Uporabnik želi dodati storitve v odprt račun.

### Koraki izvedbe:
1. Prijava v sistem.
2. Izbrati pravilen odprt račun.
3. Dodati storitev preko gumba "Dodaj službo".
4. Vnos podatkov za željeno storitev.
5. Potrditi vnos storitve.

### Rezultat
Račun, v katerem so želene storitve, in skupna vsota stroškov vseh storitev v računu.


### 4. Pridobiti polja in jih shraniti v bazo

### Kaj uporabnik želi narediti?
Uporabnik želi pridobiti polja.

### Koraki izvedbe:
1. Prijava v sistem.
2. Izbrati "Scraper"
3. Izbrati "Pridobi polja"
4. Izbrati "Pridobi z "GERK-a"
5. Izbrati "Poišči polje" in počakati, da se podatki naložijo
6. Vpisati longitudo in latitudo, ter izbrati "Poišči polje"
7. Izbrati "Shrani v Bazo"

### Rezultat
Uporabnik pridobi željeno polje iz GERK-a in ga shrani v bazo, za uporabo po potrebi.


### 5. Pridobiti podjetja in jih shraniti v bazo

### Kaj uporabnik želi narediti?
Uporabnik želi pridobiti podjetja.

### 1) Koraki izvedbe:
1. Prijava v sistem.
2. Izbrati "Scraper"
3. Izbrati "Pridobi podjetja Bizi"
4. Nastavi število željenih polj
5. Izbrati začni
6. Izbira "+" ob pridobljenem podjetju, da se shrani v bazo 

### 2) Koraki izvedbe:
1. Prijava v sistem.
2. Izbrati "Scraper"
3. Izbrati "Pridobi podjetja CompanyWall"
4. Nastavi število željenih polj
5. Izbrati začni
6. Izbira "+" ob pridobljenem podjetju, da se shrani v bazo 

### Rezultat
Uporabnik ima na voljo shraniti podjetja, ki so bila prodobljena, podjetje se shrani v bazo za nadaljno uporabo.

### 6. Dodajanje polja skozi zemljevid

### Kaj uporabnik želi narediti?
Uporabnik želi na zemljevidu izbrati polje in ga dodati v bazo.

### Koraki izvedbe:
1. Prijava v sistem.
2. Izbrati "Zemljevid"
3.1. Poiskati željeno polje po premikanju po zemljevidu
3.2. Poiskati polje po iskanju občin
4. Označiti "Način dodajanja"
5. Izbrati željeno polje z desnim klikom na polje na zemljevidu
6. Dodati Naziv in opis
7. Izbrati "Save"

### Rezultat
Uporabnik je izbral svoje polje in ga dodal v bazo za nadaljno uporabo.