Set up kong-oidc-adfs on your service using the following:

MY_SERVICE=<your_service_name>
CLIENT_ID=<the_client_id_from_adfs>
CLIENT_SECRET=<the_client_secret_copied_from_adfs>
DISCOVERY_URL=<your_adfs_server>/adfs/.well-known/openid-configuration
RELYING_PARTY_ID=<your_relying_party_id_from_adfs>

curl -i -X POST http://kong:8001/services/${MY_SERVICE}/plugins \
    --data "name=oidc-adfs" \
    --data "config.client_id=${CLIENT_ID}" \
    --data "config.client_secret=${CLIENT_SECRET}" \
    --data "config.discovery=${DISCOVERY_URL}" \
    --data "config.scope=openid profile email roles allatclaims" \
    --data "config.slack=600" \
    --data "config.use_id_token_for_userinfo=true" \
    --data "config.relying_party_trust_id=${RELYING_PARTY_ID}" \
    --data "config.auth_error_filter=error=access_denied"

Note that I've left in some defaults for things I needed, but your setup may be different. In particular, config.scope needs at least "openid" and probably "allatclaims" for additional custom claims to passed, but I'm not sure about the others and haven't played around enough to find out. Also you may want to try not passing a config.slack value and only doing so if you get errors around "token not yet valid" or similar errors. 

The config.auth_error_filter is set to force an error when ADFS authenticates but does not authorize a user, and redirects the browser back to your kong with ?error=access_denied/.......
