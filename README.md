# OpenVPN for Docker

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://raw.githubusercontent.com/chadoe/docker-openvpn/master/LICENSE)
[![Docker Pulls](https://img.shields.io/docker/pulls/martin/openvpn.svg)](https://hub.docker.com/r/martin/openvpn/)
[![Docker Stars](https://img.shields.io/docker/stars/martin/openvpn.svg)](https://hub.docker.com/r/martin/openvpn/)


Setup a tiny (~24MB), but full featured and secure OpenVPN server without effort using Docker.

## Quick Start

1. Create the `$OVPN_DATA` volume container 

        export OVPN_DATA=openvpn_data
        docker volume create --name $OVPN_DATA

2. Initialize the `$OVPN_DATA` container that will hold the configuration files and certificates

        docker run -v $OVPN_DATA:/etc/openvpn --rm martin/openvpn initopenvpn -u udp://VPN.SERVERNAME.COM

        docker run -v $OVPN_DATA:/etc/openvpn --rm -it martin/openvpn initpki

    By default this creates an RSA-2048 PKI. To create a post-quantum PKI instead, pass `-a pq` to `initopenvpn` before running `initpki`. Use `EASYRSA_KEY_SIZE=4096` with the RSA mode if you want 4096-bit keys.

    This prompts for a passphrase to protect the CA key. Use `initpki nopass` to create an unencrypted CA key. For unattended runs, set `EASYRSA_PASSOUT` (new keys) and `EASYRSA_PASSIN` (existing keys) using OpenSSL's `-pass` syntax, for example `-e EASYRSA_PASSIN=pass:secret`.

3. Start OpenVPN server process

        docker run --name openvpn -v $OVPN_DATA:/etc/openvpn -v /etc/localtime:/etc/localtime:ro -d -p 1194:1194/udp --cap-add=NET_ADMIN martin/openvpn

4. Generate a client certificate

        docker run -v $OVPN_DATA:/etc/openvpn --rm -it martin/openvpn easyrsa build-client-full CLIENTNAME

    - Or without a passphrase (only do this for testing purposes)

            docker run -v $OVPN_DATA:/etc/openvpn --rm -it martin/openvpn easyrsa build-client-full CLIENTNAME nopass

5. Retrieve the client configuration with embedded certificates

        docker run -v $OVPN_DATA:/etc/openvpn --rm martin/openvpn getclient CLIENTNAME > CLIENTNAME.ovpn

    - Or retrieve the client configuration with mssfix set to a lower value (yay Ziggo WifiSpots)

            docker run -v $OVPN_DATA:/etc/openvpn --rm martin/openvpn getclient -M 1312 CLIENTNAME > CLIENTNAME.ovpn

6. Revoke a client certificate
		
    If you need to remove access for a client then you can revoke the client certificate by running

        docker run -v $OVPN_DATA:/etc/openvpn --rm -it martin/openvpn revokeclient CLIENTNAME

7. List all generated certificate names (includes the server certificate name)

        docker run -v $OVPN_DATA:/etc/openvpn --rm martin/openvpn listcerts

8. Renew the CRL

        docker run -v $OVPN_DATA:/etc/openvpn --rm -it martin/openvpn renewcrl

* To enable (bash) debug output set an environment variable with the name DEBUG and value of 1 (using "docker -e")
        for example `docker run -e DEBUG=1 --name openvpn -v $OVPN_DATA:/etc/openvpn -v /etc/localtime:/etc/localtime:ro -d -p 1194:1194/udp --cap-add=NET_ADMIN martin/openvpn`

* To view the log output run `docker logs openvpn`, to view it realtime run `docker logs -f openvpn`

## Upgrading and choosing a PKI mode

The image pins `openvpn=2.7.10-r0`; `openvpn --version` inside the container reports 2.7.10. Compression is disabled and the server listens with `udp6`/`tcp6` (dual-stack), but both changes are backward compatible with IPv4 clients and existing RSA profiles.

The PKI algorithm is selected when the volume is initialised:

- **RSA (default):** `initopenvpn -u udp://...` followed by `initpki` creates an RSA-2048 CA, server certificate and client certificates. Existing RSA CAs, certificates and `.ovpn` profiles keep working unchanged — just recreate the container from the new image. Set `EASYRSA_KEY_SIZE=4096` for 4096-bit RSA keys.
- **Post-quantum (opt-in):** pass `-a pq` to `initopenvpn` *before* running `initpki`. This creates an ML-DSA-65 CA with TLS 1.3 and hybrid key exchange. This is a breaking change for clients: all certificates and `.ovpn` profiles must be reissued, and clients need OpenVPN 2.7+ with OpenSSL 3.5+ (for example OpenVPN for Android 0.7.69).

To switch an existing volume to PQ, back it up first:

        docker run --rm -v $OVPN_DATA:/data -v $(pwd):/backup alpine \
          tar czf /backup/openvpn-data.tgz -C /data .
        docker stop openvpn && docker rm openvpn

The `alpine` in that command is only a temporary helper image used to run `tar`; it mounts the volume at `/data` and the current host directory at `/backup`, writing `openvpn-data.tgz` to your current directory.

Then re-initialise with PQ, reissue every client and distribute the new profiles:

        docker run -v $OVPN_DATA:/etc/openvpn --rm martin/openvpn \
          initopenvpn -a pq -u udp://VPN.SERVERNAME.COM
        docker run -v $OVPN_DATA:/etc/openvpn --rm -it martin/openvpn initpki
        docker run -v $OVPN_DATA:/etc/openvpn --rm -it martin/openvpn \
          easyrsa build-client-full CLIENTNAME nopass
        docker run -v $OVPN_DATA:/etc/openvpn --rm martin/openvpn \
          getclient CLIENTNAME > CLIENTNAME.ovpn

`easyrsa renew-ca` only re-signs an existing CA with the same key to extend its validity — it cannot change the algorithm, and `build-ca` would create a new CA key and invalidate every certificate. Switching algorithms therefore requires the full re-initialisation above.

Recreate the server container from the new image. The `udp6` socket accepts IPv4 clients as before; add the IPv6 publish if your Docker host has IPv6 enabled:

        docker run --name openvpn -v $OVPN_DATA:/etc/openvpn \
          -v /etc/localtime:/etc/localtime:ro -d \
          -p 1194:1194/udp -p "[::]:1194:1194/udp" \
          --cap-add=NET_ADMIN martin/openvpn

Use `renewcrl` to refresh the CRL (default lifetime 365 days, override with `EASYRSA_CRL_DAYS`), and `easyrsa renew-ca` to extend the CA without reissuing certificates. The CA defaults to 3650 days (`EASYRSA_CA_DAYS`); server and client certificates default to 825 days (`EASYRSA_CERT_DAYS`). Put a reminder in the calendar to renew the CRL before it expires — an expired CRL makes the server reject all new connections.

## Settings and features
* OpenVPN 2.7.10 (`openvpn=2.7.10-r0` from Alpine edge)
* RSA-2048 (or 4096) or ML-DSA-65 (FIPS 204) certificates, selected with `initopenvpn -a rsa|pq`; the `easyrsa` commands stay the same
* `tun` mode because it works on the widest range of devices. `tap` mode, for instance, does not work on Android, except if the device is rooted.
* The server listens on IPv4 and IPv6 (`udp6`/`tcp6`), so clients with an IPv6 address can connect over IPv6. The tunnel itself carries IPv4 only. Docker must have IPv6 enabled and the port published on IPv6 (for example `-p "[::]:1194:1194/udp"`) for IPv6 clients to reach the container.
* The UDP server uses`192.168.255.0/24` for clients.
* TLS 1.2 (RSA mode) or TLS 1.3 (PQ mode)
* Hybrid post-quantum key agreement (X25519MLKEM768) preferred, with X25519 fallback for clients without post-quantum support
* TLS auth key for HMAC security
* Elliptic-curve/hybrid key exchange for perfect forward secrecy
* Verification of the server certificate subject
* Extended Key usage check of both client and server certificates
* RSA or ML-DSA-65 keys and signatures (SHA-256 is used for HMAC/tls-auth)
* Client certificate revocation functionality
* AES-256-GCM data channel cipher
* TLS 1.3 cipher suites (OpenSSL defaults)
* Compression disabled
* Floating client ip's enabled
* Tweaks for Windows clients
* Subnet topology (the OpenVPN 2.7 default)
* Google DNS (8.8.4.4 and 8.8.8.8)

* The configuration is located in `/etc/openvpn`
* Certificates are generated in `/etc/openvpn/pki`.


## Tested On

* Clients
  * Android, OpenVPN for Android 0.7.69 (OpenSSL 4.1) — works with both PKI modes
  * Windows: OpenVPN 2.7+ with OpenSSL 3.5+ is required for ML-DSA certificates in PQ mode; RSA mode keeps working with older clients

Clients without ML-DSA support (for example OpenVPN 2.6.x with older OpenSSL) can only connect in RSA mode. The hybrid key exchange still falls back to X25519 for clients that lack ML-KEM support.


Based on [kylemanna/docker-openvpn](https://github.com/kylemanna/docker-openvpn).
