rhua1

rpm’s (Welke repo’s zitten waar in)

·         Cd /opt/rhui/rpms/<RPM_DIR>

·         Doe in deze dir een find

·         vi ./build/SOURCES/<OPTIONAL_NAME><versie>/rh-cloud.repo

rhuicn*

htpasswd resetten

·         cd /etc/httpd/htpasswd/

·         htpasswd .<OPTIONAL_NAME>htpasswd <OPTIONAL_NAME>

rpm’s

·         ls -la /var/lib/pulp/published/yum/https/repos/protected/<OPTIONAL_NAME>/Packages/e/

Entitlement RPM opnieuw installeren

Zoek de te verwijderen rpm

# Rpm -qa | grep <DEEL_OF_HELE_PACKAGE_NAME>

Delete de oude rpm

# rpm -e <oude rpm>

Ruime alles repo’s op

# yum clean all

Download en installeer de nieuwste entitlement rpm

# rpm -Uvh <url> ([https://rhsm.<DOMAIN>/pub/katello-ca-consumer-latest.noarch.rpm](https://rhsm.%3Cdomain%3E/pub/katello-ca-consumer-latest.noarch.rpm) =  leversatellite)

gpg sign rhui rpm's

Hoi,

 

Ik heb nog eens even gekeken en blijkbaar stond er een setting verkeerd (mogelijk na een update van rhui? Maar dit weet ik niet zeker).

Ik heb het volgende toegevoegd aan /root/.rpmmacros:

%_gpg_keys 1

Nu wordt de gpg key wel meegenomen in het gegenereerde rpm package.

Verder moeten we de rpm’s in de toekomst signen, dit heb ik toegevoegd aan: /root/scripts/fixrpm.sh

echo "Signing rpm, zie voor passprase thycotic!"

rpm --addsign $DIR/RPMS/noarch/*.rpm