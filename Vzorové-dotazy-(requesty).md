# Vzorové dotazy (requesty)

Následuje příklad provolání endpointu pro získání *access tokenu*, díky kterému pak lze provést následné provolání endpointu pro vytvoření žádosti o financování nákupu.

## Authentication

### Request POST 

* CZ
  * https://apicz-test.homecredit.cz/verdun-train/authentication/v1/partner
* SK
  * https://apisk-test.homecredit.sk/verdun-train/authentication/v1/partner

```http
Header: Content-Type:application/json; charset=UTF-8

```

```javascript
Body: { "username": "testovaciusername",  "password": "test" }
```

*použijte přihlašovací údaje k testovacímu prostředí, které jste získali po registraci*

### Response POST

```javascript
{
  "expiresIn": 7200,
  "accessToken": "25167daf5c0d489f8b50ab685004ad5f", // použije se pro authorizaci v dalším requestu
  "tokenType": "bearer"
}
```

## Create application

* CZ
  * https://apicz-test.homecredit.cz/verdun-train/financing/v3/applications 
* SK
  * https://apisk-test.homecredit.sk/verdun-train/financing/v3/applications

### Request POST

```http
Header: 
  Content-Type:application/json; charset=UTF-8 
  Authorization: bearer 25167daf5c0d489f8b50ab685004ad5f 
```

```javascript
Body: {
  "customer": {
    "type": "PERSON",
    "person": {
      "contacts": [
        {
          "contactType": "EMAIL",
          "email": {
            "value": "example@centrum.cz"
          }
        }
      ]
    }
  },
  "financedSubject": {
    "type": "ORDER",
    "order": {
      "number": "123",
      "specificSymbol": "123456,
      "variableSymbol": "123456",
      "totalPrice": {
        "value": 100000,
        "currency": "CZK"
      },
      "type": "BROKERED",
      "brokered": {
        "merchantOrders": [
          {
            "name": "www.homecredit.cz",
            "url": "https://www.homecredit.cz",
            "reservationDate": "2024-05-15T22:02:45+02:00",
            "businessIdentificationNumber": "70763305",
            "totalPrice": {
              "value": 100000,
              "currency": "CZK"
            }
          }
        ]
      },
      "financings": [
        {
          "type": "INSTALLMENT",
          "installment": {},
          "amount": {
            "value": 100000,
            "currency": "CZK"
          }
        }
      ]
    }
  },
  "originationContext": {
    "channel": {
      "type": "ONLINE",
      "online": {
  "merchantUrls": {
    "approvedRedirect": "http://localhost9",
    "rejectedRedirect": "http://localhost",
    "notificationEndpoint": "http://uzjepekne.cz"
      }
    }
  }
}
```

#### SK varianta dotazu

```http
Header: 
  Content-Type:application/json; charset=UTF-8 
  Authorization: bearer 25167daf5c0d489f8b50ab685004ad5f 
```

```javascript
Body: {
  "customer": {
    "type": "PERSON",
    "person": {
      "contacts": [
        {
          "contactType": "EMAIL",
          "email": {
            "value": "example@gmail.com"
          }
        }
      ]
    }
  },
  "financedSubject": {
    "type": "ORDER",
    "order": {
      "number": "123",
      "specificSymbol": "123456,
      "variableSymbol": "123456",
      "totalPrice": {
        "value": 100000,
        "currency": "EUR"
      },
      "type": "BROKERED",
      "brokered": {
        "merchantOrders": [
          {
            "name": "www.homecredit.sk",
            "url": "https://www.homecredit.sk",
            "reservationDate": "2024-05-15T22:02:45+02:00",
            "businessIdentificationNumber": "70763305",
            "totalPrice": {
              "value": 100000,
              "currency": "EUR"
            }
          }
        ]
      },
      "financings": [
        {
          "type": "INSTALLMENT",
          "installment": {},
          "amount": {
            "value": 100000,
            "currency": "EUR"
          }
        }
      ]
    }
  },
  "originationContext": {
    "channel": {
      "type": "ONLINE",
      "online": {
  "merchantUrls": {
    "approvedRedirect": "http://localhost9",
    "rejectedRedirect": "http://localhost",
    "notificationEndpoint": "http://uzjepekne.sk"
      }
    }
  }
}
```



Na konci response se nachází atribut s údajem o bráně, na kterou je potřeba klienta obratem přesměrovat, ta může vypadat:

```javascript
{ 
…
"gatewayRedirectUrl": https://myloan.cz40a1.hciapp.net/entry;uuid=d3eddf91-08f9-43cd-a1ae-3222005ec43b 
…
}
```

Po přesměrování se klient dostane na první okno HC aplikace MyLoan, ve které dokončí kroky nezbytné pro schválení nákupu/ úvěru.