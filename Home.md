Welcome to the Blockchain Develpment Encryption Method wiki!


Initializing the class and functions
```Php
class CryptoGen{ 
public static function genKey(){
		$res = openssl_pkey_new([
			"private_key_bits" => 2048,
			"private_key_type" => OPENSSL_KEYTYPE_RSA,
		]);
openssl_pkey_export($res,$privatekey);
		return [$privatekey, openssl_pkey_get_details($res)['key']];
	}
```