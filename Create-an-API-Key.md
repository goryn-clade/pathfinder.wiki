Go the [Eve Developers Portal](https://developers.eveonline.com/)
* After signing in go to "MANAGE APPLICATIONS" → "CREATE NEW APPLICATION"
* Choose a name for your application (e.g. "Pathfinder Production")
* Enter a Description for this installation
* Change "CONNECTION TYPE" to "Authentication & API Access"
* Add the following "PERMISSIONS":
> <ul>
> <li>esi-location.read_online.v1</li>
> <li>esi-location.read_location.v1</li>
> <li>esi-location.read_ship_type.v1</li>
> <li>esi-ui.write_waypoint.v1</li>
> <li>esi-ui.open_window.v1</li>
> <li>esi-universe.read_structures.v1</li>
> <li>esi-corporations.read_corporation_membership.v1</li>
> <li>esi-clones.read_clones.v1</li>
> <li>esi-characters.read_corporation_roles.v1</li>
> </ul>
Remember to set your "CALLBACK URL" to https://[YOUR_DOMAIN]/sso/callbackAuthorization           