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

## Migrating from the previous (RSA) release

This is a **breaking** upgrade. The PKI changes from RSA-2048/SHA-256 to ML-DSA-65, TLS 1.3 becomes mandatory, compression is removed, and the server listens with `udp6`/`tcp6` (dual-stack). The image pins `openvpn=2.7.10-r0`; `openvpn --version` inside the container reports 2.7.10.

The old CA, server certificate, client certificates and `.ovpn` profiles cannot be reused. `easyrsa renew-ca` only re-signs an existing CA with the same key to extend its validity — it cannot change the algorithm, and `build-ca` would create a new CA key and invalidate every certificate. A full re-initialisation is required:

1. Back up the volume, then stop and remove the old container:

        docker run --rm -v $OVPN_DATA:/data -v $(pwd):/backup alpine \
          tar czf /backup/openvpn-data.tgz -C /data .
        docker stop openvpn && docker rm openvpn

    The `alpine` in the first command is only a temporary helper image used to run `tar`; it has nothing to do with the VPN image. It mounts the volume at `/data` and the current host directory at `/backup`, writing `openvpn-data.tgz` to your current directory.

2. Regenerate the configuration and PKI (the old config is kept as a `.bak` file):

        docker run -v $OVPN_DATA:/etc/openvpn --rm martin/openvpn \
          initopenvpn -u udp://VPN.SERVERNAME.COM
        docker run -v $OVPN_DATA:/etc/openvpn --rm -it martin/openvpn initpki

3. Reissue every client certificate and profile:

        docker run -v $OVPN_DATA:/etc/openvpn --rm -it martin/openvpn \
          easyrsa build-client-full CLIENTNAME nopass
        docker run -v $OVPN_DATA:/etc/openvpn --rm martin/openvpn \
          getclient CLIENTNAME > CLIENTNAME.ovpn

4. Recreate the server container from the new image. The `udp6` socket accepts IPv4 clients as before; add the IPv6 publish if your Docker host has IPv6 enabled:

        docker run --name openvpn -v $OVPN_DATA:/etc/openvpn \
          -v /etc/localtime:/etc/localtime:ro -d \
          -p 1194:1194/udp -p "[::]:1194:1194/udp" \
          --cap-add=NET_ADMIN martin/openvpn

5. Distribute the new `.ovpn` files. Old profiles will be rejected by the new CA.

Clients need OpenVPN 2.7+ with OpenSSL 3.5+ to validate ML-DSA certificates (for example OpenVPN for Android 0.7.69). OpenVPN 2.6.x clients no longer work.

After migration, use `renewcrl` to refresh the CRL (default lifetime 365 days, override with `EASYRSA_CRL_DAYS`), and `easyrsa renew-ca` to extend the CA without reissuing certificates. The CA defaults to 3650 days (`EASYRSA_CA_DAYS`); server and client certificates default to 825 days (`EASYRSA_CERT_DAYS`). Put a reminder in the calendar to renew the CRL before it expires — an expired CRL makes the server reject all new connections.

## Settings and features
* OpenVPN 2.7.10 (`openvpn=2.7.10-r0` from Alpine edge)
* ML-DSA-65 (FIPS 204) certificates, generated by an OpenSSL-backed PKI that keeps the same `easyrsa` commands
* `tun` mode because it works on the widest range of devices. `tap` mode, for instance, does not work on Android, except if the device is rooted.
* The server listens on IPv4 and IPv6 (`udp6`/`tcp6`), so clients with an IPv6 address can connect over IPv6. The tunnel itself carries IPv4 only. Docker must have IPv6 enabled and the port published on IPv6 (for example `-p "[::]:1194:1194/udp"`) for IPv6 clients to reach the container.
* The UDP server uses`192.168.255.0/24` for clients.
* TLS 1.3 required (ML-DSA certificate signatures)
* Hybrid post-quantum key agreement (X25519MLKEM768) preferred, with X25519 fallback for clients without post-quantum support
* TLS auth key for HMAC security
* Elliptic-curve/hybrid key exchange for perfect forward secrecy
* Verification of the server certificate subject
* Extended Key usage check of both client and server certificates
* ML-DSA-65 keys and signatures (SHA-256 is used for HMAC/tls-auth)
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
  * Android, OpenVPN for Android 0.7.69 (OpenSSL 4.1)
  * Windows: OpenVPN 2.7+ with OpenSSL 3.5+ is required for ML-DSA certificates

Clients without ML-DSA support (for example OpenVPN 2.6.x with older OpenSSL) cannot connect with the generated certificates. The hybrid key exchange still falls back to X25519 for clients that lack ML-KEM support.


Based on [kylemanna/docker-openvpn](https://github.com/kylemanna/docker-openvpn).
