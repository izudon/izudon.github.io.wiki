

# 資料

## Google

* [OpenID Connect  |  Authentication  |  Google Developers](https://developers.google.com/identity/openid-connect/openid-connect?hl=ja)
* [Openid Configuration](https://accounts.google.com/.well-known/openid-configuration)

### Auth Redirect

* endpoint: ``openid-configuration`` の ``authorization_endpoint`` 値。
  * ``https://accounts.google.com/o/oauth2/v2/auth``
* params:
  * ``client_id``
  * ``response_type``: ``code``
  * ``scope``: ``openid email``
  * ``redirect_uri``
  * ``state`` （任意）
  * ``nonce`` （任意）
  * ``login_hint`` （任意）
  * ``hd`` （任意）

### Token Request

* endpoint: ``openid-configuration`` の ``token_endpoint `` 値。
  * ``https://oauth2.googleapis.com/token``
* params:
  * ``code``
  * ``client_id``
  * ``client_secret``
  * ``redirect_uri``
  * ``grant_type``: ``authorization_code``


## Twitter

### Auth Redirect

[OAuth 2.0 Authorization Code Flow with PKCE | Docs | Twitter Developer Platform](https://developer.twitter.com/en/docs/authentication/oauth-2-0/authorization-code)

* endpoint:
  [``https://api.twitter.com/oauth/authorize``](https://developer.twitter.com/en/docs/authentication/api-reference/authorize)
* params:
  * ``client_id``
  * ``response_type``: ``code``
  * [``scope``](https://developer.twitter.com/en/docs/authentication/oauth-2-0/authorization-code)
    ``users.read``
  * ``redirect_uri``
  * ``state`` （任意）
  * ``code_challenge``
  * ``code_challenge_method``: ``plain`` ... x ``R256``

### Token Request

[OAuth 2.0 Making requests on behalf of users | Docs | Twitter Developer Platform](https://developer.twitter.com/en/docs/authentication/oauth-2-0/user-access-token)

* endpoint:
  [``https://api.twitter.com/2/oauth2/token``](https://developer.twitter.com/en/docs/authentication/oauth-2-0/authorization-code)
* params:
  * ``code``
  * ``client_id``
  * ``client_secret``
  * ``redirect_uri``
  * ``grant_type``: ``authorization_code``
  * ``code_verifier``

### Request for user-info


### Resources

* [Announcing OAuth 2.0 General Availability - Announcements - Twitter Developers](https://twittercommunity.com/t/announcing-oauth-2-0-general-availability/163555?utm_source=pocket_saves)
* [OAuth 2.0 Authorization Code Flow with PKCE | Docs | Twitter Developer Platform](https://developer.twitter.com/en/docs/authentication/oauth-2-0/authorization-code)
  * [OAuth 2.0 | Docs | Twitter Developer Platform](https://developer.twitter.com/en/docs/authentication/oauth-2-0)
  * [OAuth with the Twitter API | Docs | Twitter Developer Platform](https://developer.twitter.com/ja/docs/basics/authentication/overview/oauth)
  * [Authentication overview | Docs | Twitter Developer Platform](https://developer.twitter.com/en/docs/authentication/overview)

## Apple


### Resources

* [Openid Configuration](https://appleid.apple.com/.well-known/openid-configuration)
* [Sign in with Apple Overview - Apple Developer](https://developer.apple.com/sign-in-with-apple/)
  * [Incorporating Sign in with Apple into other platforms | Apple Developer Documentation](https://developer.apple.com/documentation/sign_in_with_apple/sign_in_with_apple_js/incorporating_sign_in_with_apple_into_other_platforms)
  * [Authenticating users with Sign in with Apple | Apple Developer Documentation](https://developer.apple.com/documentation/sign_in_with_apple/sign_in_with_apple_rest_api/authenticating_users_with_sign_in_with_apple)
    * [Generate and validate tokens | Apple Developer Documentation](https://developer.apple.com/documentation/sign_in_with_apple/generate_and_validate_tokens?utm_source=pocket_saves)
* [Sign in with Appleをサーバーサイドで実装した - Qiita](https://qiita.com/mesummery/items/195b59adc7783d8635d8)

## PayPal - o OAuth2 o OpenID Connect

* [Integrate Log in with PayPal with Identity API](https://developer.paypal.com/docs/log-in-with-paypal/)
* [Authentication](https://developer.paypal.com/api/rest/authentication/)
