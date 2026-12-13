# lunarix-ca-certificates

CA bundle packaging for Lunarix.

The Lunarix ISO build supplies the build inputs and system release version. The signed binary packages are distributed through [lunarixos/pkgr-repos](https://github.com/lunarixos/pkgr-repos).

The trust bundle is installed at `/etc/ssl/certs/ca-certificates.crt`.
`/usr/share/lunarix/ca-certificates.crt` links to the same bundle for existing
Lunarix applications.
