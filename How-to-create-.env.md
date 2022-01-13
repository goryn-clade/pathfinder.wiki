Change your location to project root, and enter vi .env and use the below information as a guide.

PROJECT_ROOT=""       # The path of the cloned repo 
CONTAINER_NAME="pf"   # docker container name prefix
DOMAIN=""             # The domain you will be using
APP_PASSWORD=""       # Password for /setup
MYSQL_PASSWORD=""     # Mysql Password
CCP_SSO_CLIENT_ID=""  # Use the SSO tokens created in step 1
CCP_SSO_SECRET_KEY="" 
CCP_ESI_SCOPES="esi-location.read_online.v1,esi-location.read_location.v1,esi-location.read_ship_type.v1,esi-ui.write_waypoint.v1,esi-ui.open_window.v1,esi-universe.read_structures.v1,esi-corporations.read_corporation_membership.v1,esi-clones.read_clones.v1,esi-characters.read_corporation_roles.v1"

Visit [Eve Dev](https://developers.eveonline.com/) to get SSO.
