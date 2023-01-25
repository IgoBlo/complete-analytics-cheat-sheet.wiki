# Что такое WSDL?
Если просто, то это язык описания сервисов, основанных на SOAP\XML.

Более формально: 
WSDL (Web Services Description Language) - это язык описания веб-служб, используемый для описания функциональности, доступной в рамках сервиса. WSDL-документы используются для того, чтобы определить, какие функции могут быть вызваны, что является входными/выходными данными, расположение URL-адреса, расположение WSDL-документа. 

![](https://upload.wikimedia.org/wikipedia/commons/c/c2/WSDL_11vs20.png)

# Пример WSDL-документа 1.0
Ниже приведён пример WSDL для простой сетевой службы, которая предоставляет информацию о котировках на бирже. Она поддерживает одну операцию GetLastTradePrice, которая разворачивается в сети с использованием SOAP 1.1 поверх HTTP-транспорта. Запрос включает аббревиатуру ценной бумаги строкового типа, а ответ цену дробного типа.

	 <message name="GetLastTradePriceInput">
	   <part name="body" element="xsd1:TradePriceRequest"/>
	 </message>


	 <message name="GetLastTradePriceOutput">
	   <part name="body" element="xsd1:TradePrice"/>
	 </message>


	 <portType name="StockQuotePortType">
	   <operation name="GetLastTradePrice">
		 <input message="tns:GetLastTradePriceInput"/>
		 <output message="tns:GetLastTradePriceOutput"/>
	   </operation>
	 </portType>


	 <binding name="StockQuoteSoapBinding" type="tns:StockQuotePortType">
	   <soap:binding style="document"
					 transport="http://schemas.xmlsoap.org/soap/http"/>
	   <operation name="GetLastTradePrice">
		 <soap:operation soapAction="http://example.com/GetLastTradePrice"/>
		 <input>
		   <soap:body use="literal"/>
		 </input>
		 <output>
		   <soap:body use="literal"/>
		 </output>
	   </operation>
	 </binding>


	 <service name="StockQuoteService">
	   <documentation>My first service</documentation>
	   <port name="StockQuotePort" binding="tns:StockQuoteBinding">
		 <soap:address location="http://example.com/stockquote"/>
	   </port>
	 </service>
	</definitions>

[Official docs](https://www.w3.org/TR/wsdl20/)