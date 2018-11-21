# All CEK Properties

```properties

cek.api-path=/ # CEK API path.
cek.client.default-locale=ja_JP # Clova client default locale.

cek.verifier.extension-id.enabled=true # Whether to verify Extension ID
cek.verifier.extension-id.id= # Expected Extension ID.

cek.verifier.signature.enabled=true # Whether to verify signed CEK Request
cek.verifier.signature.public-key=classpath:key/signature-public-key.pem # The public key file path.

logging.level.com.linecorp.clova.extension.boot.controller.CEKHandleIntentController=info # set trace when needs to log requests
logging.level.com.linecorp.clova.extension.boot.controller.advice.CEKResponseMessageValidationAdvice=info # set debug when needs to validate response
```