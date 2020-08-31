# Patron Account Administration API (PAAA)

## Funktion `newpatron`

**purpose**  
Anlegen eines neuen Benutzerkontos in ILS 

**HTTP verb and URL**  
POST https://api.ub.tu-dortmund.de/paaa/{account}/newpatron 

**scope**  
new_patron 

**Felder**

* (*) `account` = Uni-Account via URL
* (*) `givenname` = Vorname
* (*) `surname` = Nachname
* (*) `gender` = Geschlecht (1 = männlich, 2 = weiblich)
* (*) `dateofbirth` = Geburtsdatum (yyyy-mm-dd)
* (*) `email` = E-Mail-Adresse
* (*) `role` = {staff|student|uar} (eduPersonAffiliation) (ggf. Mehrfachnennung?)
	* liefert die Benutzergruppe und damit die SunRise-Aufnahmeart 
* `city` = Stadt
* `postalcode` = Postleitzahl
* `street` = Straße
* `phone` = Telefonnummer
* `addresssupplement`= Adresszusatz
* `city2` = Stadt der Zweitadresse
* `postalcode2` = Postleitzahl der Zweitadresse
* `street2` = Straße der Zweitadresse
* `phone2` = Telefonnummer der Zweitadresse
* `addresssupplement2`= Adresszusatz der Zweitadresse
* `externalid` = Matrikelnummer oder Personalnummer
* `faculty` = Fakultät
* `expires` = Gültigkeit des Kontos
* `status` = Status (z.B. {R|E|X})
* `statusdate` = Gültigkeitsdatum zum Status, falls notwendig (yyyy-mm-dd)

(*) = Pflichtfeld

**Beispiel:**

	POST /paaa/BondJamesBond/newpatron
	Host: api.ub.tu-dortmund.de
	Accept: application/json
	Authorization: Bearer a0dedc54bbfae4b
	Content-Type: application/json
	Content-Length: 300

	{
	    "givenname": "James",
	    "surname": "Bond",
	    "gender": "1",
	    "dateofbirth": "1946-08-12",
	    "city": "London",
	    "postalcode": "54321",
	    "street": "Royal Street 1",
	    "email": "agent@queen.uk.co",
		"role": "uar",
		"externalid": "123456789X",
		"faculty": "04"
	}

	HTTP/1.1 200 OK
	Content-Type: application/json; charset=utf-8
	X-Accepted-OAuth-Scopes: read_patron
	X-OAuth-Scopes: write_patron


## Funktion `updatepatron`

**purpose**  
Ändern eines Benutzerkontos in ILS 

**HTTP verb and URL**  
POST https://api.ub.tu-dortmund.de/paaa/{account}/updatepatron 

**scope**  
write_patron 

**Felder**

* (*) `account` = Uni-Account via URL
* `givenname` = Vorname
* `surname` = Nachname
* `gender` = Geschlecht (1 = männlich, 2 = weiblich)
* `dateofbirth` = Geburtsdatum (yyyy-mm-dd)
* `email` = E-Mail-Adresse
* `role` = {staff|student|uar} (eduPersonAffiliation) (ggf. Mehrfachnennung?)
* `country` = Länderkürzel
* `city` = Stadt
* `postalcode` = Postleitzahl
* `street` = Straße
* `phone` = Telefonnummer
* `addresssupplement`= Adresszusatz
* `country2` = Länderkürzel der Zweitadresse
* `city2` = Stadt der Zweitadresse
* `postalcode2` = Postleitzahl der Zweitadresse
* `street2` = Straße der Zweitadresse
* `phone2` = Telefonnummer der Zweitadresse
* `addresssupplement2`= Adresszusatz der Zweitadresse
* `externalid` = Matrikelnummer oder Personalnummer
* `faculty` = Fakultät
* `expires` = Gültigkeit des Kontos
* `status` = Status (z.B. {R|E|X})
* `statusdate` = Gültigkeitsdatum zum Status, falls notwendig (yyyy-mm-dd)

(*) = Pflichtfeld

**Beispiel 1: Ändern von Name und Geschlecht**

	POST /paaa/BondJamesBond/updatepatron
	Host: api.ub.tu-dortmund.de
	Accept: application/json
	Authorization: Bearer a0dedc54bbfae4b
	Content-Type: application/json
	Content-Length: 114

	{
	    "givenname": "James",
	    "surname": "Blond",
	    "gender": "2"
	}


	HTTP/1.1 200 OK
	Content-Type: application/json; charset=utf-8
	X-Accepted-OAuth-Scopes: read_patron
	X-OAuth-Scopes: write_patron

**Beispiel 2: Ändern der OPACPin**

	POST /paaa/BondJamesBond/updatepatron
	Host: api.ub.tu-dortmund.de
	Accept: application/json
	Authorization: Bearer a0dedc54bbfae4b
	Content-Type: application/json
	Content-Length: 25

	{
	    "opacpin": "Bla!bla!bla"
	}

	HTTP/1.1 200 OK
	Content-Type: application/json; charset=utf-8
	X-Accepted-OAuth-Scopes: read_patron
	X-OAuth-Scopes: write_patron


## Funktion `blockpatron`

**purpose**  
Sperren eines Benutzerkontos in ILS 

**HTTP verb and URL**  
POST https://api.ub.tu-dortmund.de/paaa/{account}/blockpatron 

**scope**  
write_patron 

**Felder**

* (*) `account` = Uni-Account via URL
* `block` = `Block`
	* `key` = Code des Sperrgrunds
	* `description` = Beschreibung des Sperrgrunds
	* `date` = Datum der Sperre (yyyy-mm-dd) 

(*) = Pflichtfeld

**Beispiel:**

	POST /paaa/BondJamesBond/blockpatron
	Host: api.ub.tu-dortmund.de
	Accept: application/json
	Authorization: Bearer a0dedc54bbfae4b
	Content-Type: application/json
	Content-Length: 101

	{
	    "key": "3",
	    "description": "Ausweis verloren",
	    "date": "2014-03-21"
	}


	HTTP/1.1 200 OK
	Content-Type: application/json; charset=utf-8
	X-Accepted-OAuth-Scopes: read_patron
	X-OAuth-Scopes: write_patron


## Funktion `unblockpatron`

**purpose**  
Sperren eines Benutzerkontos in ILS 

**HTTP verb and URL**  
POST https://api.ub.tu-dortmund.de/paaa/{account}/unblockpatron 

**scope**  
write_patron 

**Felder**

* (*) `account` = Uni-Account via URL
* `block` = `Block`
	* `key` = Code des Sperrgrunds
	* `description` = Beschreibung des Sperrgrunds
	* `date` = Datum der Sperre (yyyy-mm-dd) 

(*) = Pflichtfeld

**Beispiel:**

	POST /paaa/BondJamesBond/unblockpatron
	Host: api.ub.tu-dortmund.de
	Accept: application/json
	Authorization: Bearer a0dedc54bbfae4b
	Content-Type: application/json
	Content-Length: 101

	{
	    "key": "3",
	    "description": "Ausweis verloren",
	    "date": "2014-03-24"
	}

	HTTP/1.1 200 OK
	Content-Type: application/json; charset=utf-8
	X-Accepted-OAuth-Scopes: read_patron
	X-OAuth-Scopes: write_patron

## Funktion `deletepatron`

**purpose**  
Löschen eines Benutzerkontos im ILS 

**HTTP verb and URL**  
DELETE https://api.ub.tu-dortmund.de/paaa/{account} 

**scope**  
delete_patron 

**Felder**

* (*) `account` = Uni-Account via URL

(*) = Pflichtfeld

**Beispiel:**

	DELETE /paaa/BondJamesBond
	Host: api.ub.tu-dortmund.de
	Accept: application/json
	Authorization: Bearer a0dedc54bbfae4b

	HTTP/1.1 200 OK
	Content-Type: application/json; charset=utf-8
	X-Accepted-OAuth-Scopes: read_patron
	X-OAuth-Scopes: write_patron

## Funktion `newfee`

**Ziel**  
Diese Funktion ermöglicht es, Gebühren zu buchen. Für den Datentyp `money` siehe [PAIA 2.5 Data types](http://gbv.github.io/paia/paia.html#data-types)

Es kann mit einem Funktionsaufruf eine Gebührenbuchung übergeben werden. Im Fehlerfall wird definitiv keine Position gebucht.

**HTTP verb and URL**  
POST https://api.ub.tu-dortmund.de/paaa/{account}/newfee 

**Scope**  
write_fees 

**Felder**

* (*) `account` = Uni-Account via URL
* `fee` = `Fee`
	* `amount` = Betrag. Für den Datentyp `money` siehe [PAIA 2.5 Data types](http://gbv.github.io/paia/paia.html#data-types)
	* `about` = Gebührengrund
	* `feeid` = Code des Gebührengrundes (4 oder 04 für "Unicard-Ersatzgebühr")

(*) = Pflichtfeld

**Beispiel:**

	POST /paaa/BondJamesBond/newfee
	Host: api.ub.tu-dortmund.de
	Accept: application/json
	Authorization: Bearer a0dedc54bbfae4b

	Content-Type: application/json
	Content-Length: 108

	{
	    "amount": "3.00 EUR",
	    "about": "Unicard-Ersatzgebühr",
	    "feeid": "4"
	}

**Response:**


	HTTP/1.1 200 OK
	Content-Type: application/json; charset=utf-8
	X-Accepted-OAuth-Scopes: read_patron
	X-OAuth-Scopes: write_patron

	{"fee":[{"success":"true"}]}

**Fehler:**

* `errorcode` = string 	Reason for error, code
* `errortext` = string 	Reason for error, text 

Codes:

* 570 = unknown patron

Beispiele:


	HTTP/1.1 400 OK
	Content-Type: application/json; charset=utf-8
	X-Accepted-OAuth-Scopes: read_patron
	X-OAuth-Scopes: write_patron

	{"fee":[{"success":"false","errorcode":"570","errortext":"unknown patron"}]}

---

![Creative Commons License](http://i.creativecommons.org/l/by/4.0/88x31.png)

This work is licensed under a [Creative Commons Attribution 4.0 International License (CC BY 4.0)](http://creativecommons.org/licenses/by/4.0/)

--- 
