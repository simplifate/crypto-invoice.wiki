Dokumentace API
===============

Komunikace s blockchain observery 
---------------------------------

V případě, že chce WebAPI požádat o novou adresu pro nově vloženou fakturu, vytvoří JSON RPC request pro metodu `GetNewAddress(int InvoiceID, string XPUB)`, a vloží ho do RabbitMQ do fronty příslušné měny (např. fronta `BTC`, pokud žádá o Bitcoinovou adresu).

Jako odpověď obdrží request `SetAddress(int InvoiceID, string CurrencyCode, string Address)`. Ten se objeví ve frontě s názvem `WebAPI`, a v tuto chvíli už blockchain observer novou adresu sleduje.
Při obdržení transakce poprvé (nepotvrzené) Blockchain observer pošle do RabbitMQ zprávu `TransactionSeen(string CurrencyCode, string Address, double Amount, string TXID)` a `TransactionConfirmed(string CurrencyCode, string Address, double Amount, string TXID)` ve chvíli, kdy má dostatečný počet potvrzení.

Ukázka requestu pro RabbitMQ, message je JSON RPC notification zakódovaný v UTF-8:

`{"jsonrpc": "2.0", "method": "GetNewAddress", "params": {"InvoiceID": 1, "XPUB": "xpub123456"}}`


### `GetNewAddress(int InvoiceID, string XPUB)`
  
**Popis:** *Odesílá na Blockchain observer JSON RPC požadavek na vytvoření nové adresy pro nově vytvořenou fakturu.*

**Parametry:** `int InvoiceID, string XPUB` *Id faktury, XPUB*

**Název fronty:** *podle kryptoměny: BTC (pro Bitcoin) nebo LTC (pro Litecoin)*


### `SetAddress(int InvoiceID, string CurrencyCode, string Address)`
  
**Popis:** *Vygeneruje novou adresu pro WebAPI (Blockchain Observer) a začne ji sledovat.*

**Parametry:** `int InvoiceID, string CurrencyCode, string Address` *Id faktury, kód měny, adresa*

**Název fronty:** *WebAPI*


### `TransactionSeen(string CurrencyCode, string Address, double Amount, string TXID, int Timestamp)`
  
**Popis:** *Oznámí, že na adresu přišla transakce, ale ještě není potvrzená v Blockchainu.*

**Parametry:** `string CurrencyCode, string Address, double Amount, string TXID, int Timestamp` *kód měny, adresa, částka transakce, Id transakce, čas transakce ve formátu unix epoch*

**Název fronty:** *WebAPI*


### `TransactionConfirmed(string CurrencyCode, string Address, double Amount, string TXID, int Timestamp)`
  
**Popis:** *V případě, že má transakce dostatečný počet potvrzení, odstraní ji ze sledování na Blockchain Observeru.*

**Parametry:** `string CurrencyCode, string Address, double Amount, string TXID, int Timestamp` *kód měny, adresa, částka transakce, Id transakce, čas transakce ve formátu unix epoch*

**Název fronty:** *WebAPI*


REST API
--------

### POST `api/invoices`
  
**Popis:** *Vytvoří novou fakturu.*

**Návratová hodnota:** `Guid InvoiceGuid` *Guid primary key type* 

**Parametry:** `Invoice invoice, List<IFormFile> file`

**Podmínka autorizace:** *ano*
 

### GET `api/invoices`  

**Popis:** *Vrátí seznam všech faktur.*

**Návratová hodnota:** `List<Invoice>` *s hodnotami* `int Id` *a* `string Name` 

**Parametry:** *ne*

**Podmínka autorizace:** *ano*


### GET `api/invoices/{invoice_id}`  

**Popis:** *Vrátí fakturu na základě ID.*

**Návratová hodnota:** *objekt datového typu* `Invoice`

**Parametry:** `int invoice_id` *id faktury*

**Podmínka autorizace:** *ano*


### PUT `api/invoices/{id}`  

**Popis:** *Editace stávající faktury.*

**Návratová hodnota:** *žádná* 

**Parametry:** `int invoice_id,Invoice invoiceModel` *id faktury, objekt typu* `Invoice`

**Podmínka autorizace:** *ano*


### DELETE `api/invoices/{id}`  

**Popis:** *Smaže existující fakturu.*

**Návratová hodnota:** *žádná*

**Parametry:** `int id` *id faktury*

**Podmínka autorizace:** *ano*


### GET `api/invoices/init`

**Popis:** *Inicializace dat pro faktury.*

**Návratová hodnota:**  *objekt* `InvoiceInitDataAjaxModel` *s vlastnostmi:*

```
 string UserId { get; set; }
 public string DisplayName
 public List<object> InvoiceList
```

**Parametry:** *žádné*

**Podmínka autorizace:** *ano*


### GET `api/user-settings/{id}` 

**Popis:** *Vrátí uživatelská nastavení.*

**Návratová hodnota:** *objekt* `UserSettingsAjaxModel` *s vlastnostmi:* 

```
 string BTCXPUB
 string LTCXPUB
 string ETHAccount
 string XMRAddress
 string XMRPrivateViewKey
 string XMRPublicViewKey
```

**Parametry:** `string id` *id uživatele*

**Podmínka autorizace:** *ano*

 
### PUT `api/user-settings/{id}`  

**Popis:** *Upraví existující uživatelské nastavení.*

**Návratová hodnota:** *žádná* 

**Parametry:** `string id, UserSettingsAjaxModel model` *id uživatele, objekt typu* `UserSettingsAjaxModel`

**Podmínka autorizace:** *ano*


### GET `api/[controller]/sendFromQueue`  

**Popis:** *Odešle e-maily z fronty.*

**Návratová hodnota:** *žádná* 

**Parametry:** *žádné*

**Podmínka autorizace:** *ne*

Autentikace
---------------------------------

### POST `api/account/login`

**Popis:** *Přihlásí uživatele pomocí e-mailu a hesla, pokud jsou správné, dále nastaví pro response header autentizační cookie pro další používání aplikace bez přihlášení.*

**Návratová hodnota:** *žádná*

**Parametry:** `LoginViewModel model, string returnUrl` *objekt typu* `LoginViewModel`*, URL k přesměrování, může mít hodnotu NULL.*

**Podmínka autorizace:** *ne*
