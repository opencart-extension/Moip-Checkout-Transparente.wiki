Se você recebeu uma mensagem como essa (ver abaixo), então siga o passo a passo.

 > Para atender as normas técnicas do PCI Compliance, o Moip desativará os protocolos TLS 1.0 e 1.1 a partir de 30/06/2018. Essa ação visa tornar ainda mais segura a transição de informações entre o seu ambiente e o ambiente Moip.

**Tutorial:**
1. Acesse o arquivo `catalog/model/payment/moip.php`
2. Procure o trecho `CURLOPT_SSLVERSION => 1`, caso não encontrei, procure por `CURLOPT_POST => true,`
3. Caso tenha encontrado o trecho `CURLOPT_SSLVERSION => 1`, basta substitui-lo para `CURLOPT_SSLVERSION => CURL_SSLVERSION_TLSv1_2`
4. Caso não tenha encontrado o trecho anterior, basta adicionar `CURLOPT_SSLVERSION => CURL_SSLVERSION_TLSv1_2` após `CURLOPT_POST => true,`

**Exemplo de como deve ficar:**

	$options = array(
		CURLOPT_URL => $action,
		CURLOPT_HTTPHEADER => $header,
		CURLOPT_POST => true,
		CURLOPT_POSTFIELDS => $postfields,
		CURLOPT_RETURNTRANSFER => true,
		CURLOPT_SSLVERSION => CURL_SSLVERSION_TLSv1_2
	);