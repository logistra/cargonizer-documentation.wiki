|||
|---|---|
|Endpoint|/transport_agreements|
|[Formats](Sending-Requests#formats)|XML, JSON|
|[Authentication](Authentication) required?|Yes|
|[Sender ID](Authentication#supplying-a-sender-id) required?|Yes|

## Transport Agreements
A transport agreement represents an agreement between you and a carrier to transport your goods. To create a consignment you must supply the `ID` of a valid transport agreement for the carrier, `product` and `services` you want to use. This resource will also give you the rules and limitations of the products and services the carrier provide. Only transport agreements, carriers, products and services that is activated on your Cargonizer account will be returned in the response.

## Usage
Getting a list of transport agreements

<sub>_cURL_</sub>
```bash
curl -g -XGET -H'X-Cargonizer-Key: 12345' -H'X-Cargonizer-Sender: 678' 'https://api.cargonizer.no/transport_agreements.xml'
```
<sub>_HTTP_</sub>
```
GET /transport_agreements.xml HTTP/1.1
Host: cargonizer.no
X-Cargonizer-Key: 12345
X-Cargonizer-Sender: 678
```
<sub>_Pseudocode_</sub>
```
http = new HTTPRequest();
http.method = 'GET';
http.url = 'https://api.cargonizer.no/transport_agreements.xml';
http.headers.add('X-Cargonizer-Key', '12345');
http.headers.add('X-Cargonizer-Sender', '678');
response = http.execute();
```
## Response
```xml
<transport-agreements>
  <transport-agreement>
    <id>1</id>
    <description>Standard</description>
    <number>12345</number>
    <carrier>
      <identifier>bring</identifier>
      <name>Bring</name>
    </carrier>
    <products>
      <product>
        <identifier>bring_bedriftspakke</identifier>
        <name>Bedriftspakke</name>
        <services>
          <service>
            <identifier>bring_oppkrav</identifier>
            <name>Postoppkrav</name>
            <attributes>
              <attribute>
                <identifier>amount</identifier>
                <type>float</type>
                <required>true</required>
                <min>50</min>
                <!-- Minimum value for this attribute -->
                <max>5000</max>
                <!-- Maximum value for this attribute -->
              </attribute>
              <attribute>
                <identifier>currency</identifier>
                <type>string</type>
                <required>true</required>
                <!-- Allowed values for this attribute -->
                <values>
                  <value description="Norway NOK">nok</value>
                  <value description="Sweden SEK">sek</value>
                  <value description="Denmark DKK">dkk</value>
                </values>
              </attribute>
            </attributes>
          </service>
        </services>
      </product>
    </products>
  </transport-agreement>
</transport-agreements>
```

## Query String Parameters
You can filter the returned list of transport agreements by supplying a `carrier`or `product` identifier.
A filter will only return transport agreements having the specified parameter. Will speed up response time if you have a lot of transport agreements activated in Cargonizer.
* carrier
* product

Returning only transport agreements with the carrier Bring
```bash
curl -g -XGET -H'X-Cargonizer-Key: 12345' -H'X-Cargonizer-Sender: 678' \
'https://api.cargonizer.no/transport_agreements.xml?carrier_id=bring'


```
Returning only transport agreements with the produc Servicepakke
```bash
curl -g -XGET -H'X-Cargonizer-Key: 12345' -H'X-Cargonizer-Sender: 678' \
'https://api.cargonizer.no/transport_agreements.xml?product_id=bring_servicepakke'
```
