# Access Token Signature Algorithm

## Security configuration

Refer to [SecurityConfiguration](src/main/java/io/github/gbaso/sig/SecurityConfiguration.java).

- A filter chain is configured with default settings for `client_credentials` flow.
- A client registration is defined in [application.yaml](src/main/resources/application.yaml) and
  picked up
  by [OAuth2AuthorizationServerConfiguration](https://github.com/spring-projects/spring-boot/blob/cfee3f10f4fc02c9d0bb3a8b8f85b8f4e5d5012d/module/spring-boot-security-oauth2-authorization-server/src/main/java/org/springframework/boot/security/oauth2/server/authorization/autoconfigure/servlet/OAuth2AuthorizationServerConfiguration.java#L44-L49).
- A jwk source is defined based on an elliptic curve key (`P-256`). In production this would read
  from a data store and rotated as needed.

## Testing

See [HTTP request](oauth2-token.http).

Obtaining a token works with RSA keys, fails otherwise with message: 

> org.springframework.security.oauth2.jwt.JwtEncodingException: An error occurred while attempting to encode the Jwt: Failed to select a JWK signing key
