## Listing printers

|||
|---|---|
|Endpoint|/printers|
|[Formats](Sending-Requests#formats)|XML, JSON|
|[Authentication](Authentication) required?|Yes|
|[Sender ID](Authentication#supplying-a-sender-id) required?|No|
|Requires [DirectPrint](https://logistra.no/01-produkter/directprint.html) physically connected to thermal printer(s)|No|

### Getting a list of all printers

<sub>_cURL_</sub>
```bash
curl -g -XGET -H'X-Cargonizer-Key: 12345' 'https://cargonizer.no/printers.json'
```

<sub>_HTTP_</sub>
```
GET /printers.json HTTP/1.1
Host: cargonizer.no
X-Cargonizer-Key: 12345
```

<sub>_Pseudocode_</sub>
```
http = new HTTPRequest();
http.method = 'GET';
http.url = 'https://cargonizer.no/printers.json';
http.headers.add('X-Cargonizer-Key', '12345');
response = http.execute();
```

## Printing labels

|||
|---|---|
|Endpoint|/printers|
|[Formats](Sending-Requests#formats)|XML, JSON|
|[Authentication](Authentication) required?|Yes|
|[Sender ID](Authentication#supplying-a-sender-id) required?|Yes|
|Requires [DirectPrint](https://logistra.no/01-produkter/directprint.html) physically connected to thermal printer(s)|Yes|

Labels can be sent directly to a registered printer, or they can be downloaded as a PDF file. Both of these endpoints take a list of consignment- and item IDs, such that you may provide an entire consignment (one or more labels for one or more items) or a single consignment item (one label) to print.

### Sending labels to a printer

<sub>_cURL_</sub>
```bash
curl -g -XPOST -H'X-Cargonizer-Key: 12345' -H'X-Cargonizer-Sender: 678' 'https://cargonizer.no/consignments/label_direct?printer_id=123&consignment_ids[]=1&consignment_ids[]=2&piece_ids[]=3&piece_ids[]=4'
```

<sub>_HTTP_</sub>
```
POST /consignments/label_direct?printer_id=123&consignment_ids[]=1&consignment_ids[]=2&piece_ids[]=3&piece_ids[]=4 HTTP/1.1
Host: cargonizer.no
X-Cargonizer-Key: 12345 X-Cargonizer-Sender: 678
```

<sub>_Pseudocode_</sub>
```
http = new HTTPRequest();
http.method = 'POST';
http.url = 'https://cargonizer.no/consignments/label_direct?printer_id=123&consignment_ids[]=1&consignment_ids[]=2&piece_ids[]=3&piece_ids[]=4';
http.queryStringParameters.set('printer_id', '123');
http.queryStringParameters.set('consignment_ids[]', '1');
http.queryStringParameters.set('consignment_ids[]', '2');
http.queryStringParameters.set('piece_ids[]', '3');
http.queryStringParameters.set('piece_ids[]', '4');
http.headers.add('X-Cargonizer-Key', '12345');http.headers.add('X-Cargonizer-Sender: 678');response = http.execute();
```

## Getting labels as PDF
|||
|---|---|
|Endpoint|/printers|
|[Formats](Sending-Requests#formats)|XML, JSON|
|[Authentication](Authentication) required?|Yes|
|[Sender ID](Authentication#supplying-a-sender-id) required?|Yes|

<sub>_cURL_</sub>
```bash
curl -g -XGET -H'X-Cargonizer-Key: 12345' -H'X-Cargonizer-Sender: 678' 'https://cargonizer.no/consignments/label_pdf?consignment_ids[]=1&consignment_ids[]=2&piece_ids[]=3&piece_ids[]=4'
```

<sub>_HTTP_</sub>
```
GET /consignments/label_pdf?consignment_ids[]=1&consignment_ids[]=2&piece_ids[]=3&piece_ids[]=4 HTTP/1.1
Host: cargonizer.no
X-Cargonizer-Key: 12345
X-Cargonizer-Sender: 678
```

<sub>_Pseudocode_</sub>
```
http = new HTTPRequest();
http.method = 'GET';
http.url = 'https://cargonizer.no/consignments/label_pdf?consignment_ids[]=1&consignment_ids[]=2&piece_ids[]=3&piece_ids[]=4';
http.queryStringParameters.set('consignment_ids[]', '1');
http.queryStringParameters.set('consignment_ids[]', '2');
http.queryStringParameters.set('piece_ids[]', '3');
http.queryStringParameters.set('piece_ids[]', '4');
http.headers.add('X-Cargonizer-Key', '12345');
http.headers.add('X-Cargonizer-Sender', '678');
response = http.execute();
```


## Generating waybill and goods declaration
|||
|---|---|
|Endpoint|/printers|
|[Formats](Sending-Requests#formats)|XML, JSON|
|[Authentication](Authentication) required?|Yes|
|[Sender ID](Authentication#supplying-a-sender-id) required?|Yes|

### Getting waybill as PDF

<sub>_cURL_</sub>
```bash
curl -g -XGET -H'X-Cargonizer-Key: 12345' -H'X-Cargonizer-Sender: 678' 'https://cargonizer.no/consignments/waybill_pdf?consignment_ids[]=1&consignment_ids[]=2'
```

<sub>_HTTP_</sub>
```
GET /consignments/waybill_pdf?consignment_ids[]=1&consignment_ids[]=2 HTTP/1.1
Host: cargonizer.no
X-Cargonizer-Key: 12345
X-Cargonizer-Sender: 678
```

<sub>_Pseudocode_</sub>
```
http = new HTTPRequest();
http.method = 'GET';
http.url = 'https://cargonizer.no/consignments/waybill_pdf?consignment_ids[]=1&consignment_ids[]=2';
http.queryStringParameters.set('consignment_ids[]', '1');
http.queryStringParameters.set('consignment_ids[]', '2');
http.headers.add('X-Cargonizer-Key', '12345');
http.headers.add('X-Cargonizer-Sender', '678');
response = http.execute();
```

### Getting goods declaration as PDF

<sub>_cURL_</sub>
```bash
curl -g -XGET -H'X-Cargonizer-Key: 12345' -H'X-Cargonizer-Sender: 678' 'https://cargonizer.no/consignments/goods_declaration_pdf?consignment_ids[]=1&consignment_ids[]=2'
```

<sub>_HTTP_</sub>
```
GET /consignments/goods_declaration_pdf?consignment_ids[]=1&consignment_ids[]=2 HTTP/1.1
Host: cargonizer.no
X-Cargonizer-Key: 12345
X-Cargonizer-Sender: 678
```

<sub>_Pseudocode_</sub>
```
http = new HTTPRequest();
http.method = 'GET';
http.url = 'https://cargonizer.no/consignments/goods_declaration_pdf?consignment_ids[]=1&consignment_ids[]=2';
http.queryStringParameters.set('consignment_ids[]', '1');
http.queryStringParameters.set('consignment_ids[]', '2');
http.headers.add('X-Cargonizer-Key', '12345');
http.headers.add('X-Cargonizer-Sender', '678');
response = http.execute();
```

