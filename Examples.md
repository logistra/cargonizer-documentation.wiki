<details>
<summary><em>Bring - Betale ved utlevering (COD)</em></summary>

```xml
<service id="bring2_cash_on_delivery">
  <amount>4571</amount>
  <account>34541024533</account>
  <currency>NOK</currency>
  <reference>1000076353545222</referenced> <-- Optional -->
</service>
```
</details>

<details>
<summary><em>DHL Express - Electronic Invoice</em></summary>

All possible values shown here. Please contact DHL Express for further details

```xml
<service id="dhl_express_electronic_invoice_edi">
   <consignor_eori_no></consignor_eori_no>
   <consignor_tax_id_vat_no></consignor_tax_id_vat_no>
   <consignor_ioss_osr_lvg_voec_no>string</consignor_ioss_osr_lvg_voec_no>
   <consignor_ioss_osr_lvg_voec_country>string</consignor_ioss_osr_lvg_voec_country>
   <consignee_tax_id_vat_no></consignee_tax_id_vat_no>
   <consignee_ioss_osr_lvg_voec_no>string</consignee_ioss_osr_lvg_voec_no>
   <consignee_eori_no>string</consignee_eori_no>
   <billed_to_name>Mr Joe</billed_to_name>
   <billed_to_address1>Street 3</billed_to_address1>
   <billed_to_address2></billed_to_address2>
   <billed_to_country>IT</billed_to_country>
   <billed_to_postcode>232522</billed_to_postcode>
   <billed_to_city>Roma</billed_to_city>
   <billed_to_phone></billed_to_phone>
   <billed_to_tax_id_vat_no></billed_to_tax_id_vat_no>
   <billed_to_contact_name>string</billed_to_contact_name>
   <billed_to_email>string</billed_to_email>
   <billed_to_eori_no>string</billed_to_eori_no>
   <billed_to_ioss_osr_lvg_voec_no>string</billed_to_ioss_osr_lvg_voec_no>
   <billed_to_ioss_osr_lvg_voec_country>string</billed_to_ioss_osr_lvg_voec_country>
   <bank_inn></bank_inn>
   <bank_ogrn></bank_ogrn>
   <bank_kpp></bank_kpp>
   <bank_okpo></bank_okpo>
   <bank_settlement_account_usd_eur></bank_settlement_account_usd_eur>
   <bank_settlement_account_rur></bank_settlement_account_rur>
   <bank_name></bank_name>
   <invoice_number></invoice_number>
   <exporter_id></exporter_id>
   <exporter_code></exporter_code>
   <exporter_name>string</exporter_name>
   <exporter_address1>string</exporter_address1>
   <exporter_address2>string</exporter_address2>
   <exporter_country>string</exporter_country>
   <exporter_postcode>string</exporter_postcode>
   <exporter_city>string</exporter_city>
   <exporter_phone>string</exporter_phone>
   <exporter_contact_name>string</exporter_contact_name>
   <exporter_email>string</exporter_email>
   <exporter_tax_id_vat_no>string</exporter_tax_id_vat_no>
   <exporter_eori_no>string</exporter_eori_no>
   <exporter_ioss_osr_lvg_voec_no>string</exporter_ioss_osr_lvg_voec_no>
   <exporter_ioss_osr_lvg_voec_country>string</exporter_ioss_osr_lvg_voec_country>
   <other_remarks></other_remarks>
   <reason_for_export>ENUM</reason_for_export> <!-- REQUIRED -->
   <type_of_export>ENUM</type_of_export> <!-- REQUIRED -->
   <other_charges></other_charges>
   <freight_cost></freight_cost>
   <insurance_cost></insurance_cost>
   <total_goods_value>decimal</total_goods_value>
   <currency_code></currency_code>
   <terms_of_payment></terms_of_payment>
   <payer_of_gst_vat></payer_of_gst_vat>
   <duty_taxes_acct>Receiver Will Pay</duty_taxes_acct>
   <duty_tax_billing_service></duty_tax_billing_service>
   <requiere_pedimento></requiere_pedimento>
   <ultimate_consignee></ultimate_consignee>
   <exemption_citation></exemption_citation>
   <type_of_invoice>ENUM</type_of_invoice> <!-- choose between proforma or commercial -->
   <eea_declaration>true</eea_declaration>
   <authorization_number>65655522</authorization_number>
   <place_of_incoterms>string</place_of_incoterms>
   <signature>string</signature>
   <signature_name>string</signature_name>
   <invoice_date_time>DateTime: Eks: 2023-02-21T12:05</invoice_date_time>
   <export_or_import>ENUM</export_or_import>
   <commercial_or_personal>ENUM</commercial_or_personal>
   <origin_eeclaration_text_with_or_without_exporter_id>string</origin_eeclaration_text_with_or_without_exporter_id>
   <data>
        {
            "items": [
              {
                "description": "Batteries",
                "commodity_code": "BT123",
                "quantity": 300,
                "unit_value": 0.5,
                "sub_total_value": 150,
                "net_weight": 10,
                "gross_weight": 15,
                "country_of_origin": "DK"
                "part_number": "string",
                "eccn_number": "string",
                "sku_number": "string",
                "gst_paid": boolean,
                "original_export_date": "string: eks: 2022-01-01",
                "original_outbound_carrier": "string",
                "original_export_tracking_id": "string",
              },
              {
                "description": "Flux Capacitor",
                "commodity_code": "FX3000",
                "quantity": 1,
                "unit_value": 10,
                "sub_total_value": 10,
                "net_weight": 500,
                "gross_weight": 500,
                "country_of_origin": "DE"
                "part_number": "string",
                "eccn_number": "string",
                "sku_number": "string",
                "gst_paid": boolean,
                "original_export_date": "string: eks: 2022-01-01",
                "original_outbound_carrier": "string",
                "original_export_tracking_id": "string",
              },
              {
                "description": "Units",
                "commodity_code": "XX99",
                "quantity": 45,
                "unit_value": 1.99,
                "sub_total_value": 89.55,
                "net_weight": 2,
                "gross_weight": 3.5,
                "country_of_origin": "FI"
                "part_number": "string",
                "eccn_number": "string",
                "sku_number": "string",
                "gst_paid": boolean,
                "original_export_date": "string: eks: 2022-01-01",
                "original_outbound_carrier": "string",
                "original_export_tracking_id": "string",
              }
            ]
          }
   </data>
</service> 
```

Here is the list of `ENUM` values for those fields marked as ENUM above:

`type_of_export`: permanent, temporary, return, repair

`reason_for_export`: P, T, D, M, I, C, E, S, G, U, W, D, F, R

**P** PERMANENT

**R** RETURN FOR REPAIR T TEMPORARY

**M** USED EXIBITION GOODS TO ORIGIN

**I** INTERCOMPANY_USE

**C** COMMERCIAL PURPOSE/ SALE

**E** PERSONAL BELONGINGS/PERSONAL USE S SAMPLE G GIFT

**U** RETURN TO ORIGIN

**W** WARRANTY REPLACEMENT D DIPLOMATIC GOODS F DEFENCE MATERIAL

`commercial_or_personal`: commercial, personal 

`export_or_import`: import, export 

`type_of_invoice`: proforma, commercial

</details>