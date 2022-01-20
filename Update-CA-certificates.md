Starting with wti 2.4.9 we do not provide our CA certificate.

If you're using Linux, you can use your package manager to update the CA certificates.

``` bash
apt-get update ca-certificates
yum update ca-certificates
```

On RVM on OSX, you can run

``` bash
rvm osx-ssl-certs update all
```

If you don't use RVM, you can extract the certificates from Apple's Keychain yourself.

``` bash
cert_file="$( openssl version -d | awk -F'"' '{print $2}' )/cert.pem"
mkdir -p "${cert_file%/*}"
security find-certificate -a -p /Library/Keychains/System.keychain > "$cert_file"
security find-certificate -a -p /System/Library/Keychains/SystemRootCertificates.keychain >> "$cert_file"
```