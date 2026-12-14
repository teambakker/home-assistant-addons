# Team Bakker Home Assistant add ons

Add on repository whose add ons Home Assistant Supervisor builds on the host from source. No registry image, no credentials.

Add this repository URL in Home Assistant under Settings, Add ons, Add on store, Repositories.

## hamh

Home Assistant Matter Hub built from `teambakker/home-assistant-matter-hub`. Same options and ingress as the stock add on; slug `hamh`.

The source is chosen by the `HAMH_REF` build arg in `hamh/Dockerfile` (a branch, tag or full commit hash; currently the full hash of the fork commit this version was released from). To change it: edit the default, bump `version` in `hamh/config.yaml`, merge. Supervisor then offers the update and rebuilds on the host.

The first build compiles the whole Hub on the Home Assistant host and takes several minutes.
