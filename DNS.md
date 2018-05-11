# Configuration du DNS
On récupère l'image bind:

    docker pull sameersbn/bind

Ensuite on lance le container

    docker run --name bind -d \
      -p 53:53/tcp -p 53:53/udp \
      -v /srv/docker/bind:/data \
      sameersbn/bind

***
### Création du fichier de zone
Lorsque le dns est installé, on peut le configurer

    cd /srv/docker/bind/bind/etc \
    sudo vim named.conf.local

    //
    // Do any local configuration here
    //

    // Consider adding the 1918 zones here, if they are not used in your
    // organization
    //include "/etc/bind/zones.rfc1918";

    zone "wt8.ephec-ti.be" {
        type master;
        file "/etc/bind/db.wt8.ephec-ti.be";
    };

Ensuite on crée le fichier de zone

    sudo vim db.wt8.ephec-ti.be

    $TTL 604800     ; 1 semaine
    $ORIGIN wt8.ephec-ti.be.
    @       IN SOA  ns1.wt8.ephec-ti.be. admin.wt8.ephec-ti.be. (
                                    2018050001 ;serial
                                    3600       ; refresh (1 hour)
                                    3000       ; retry (50 minutes)
                                    4619200    ; expire (7 weeks)
                                    604800     ; minimum (1 week)
                                    )

    @               IN      NS      ns1.wt8.ephec-ti.be.
    ns1             IN      A       54.37.65.57

    www             IN      CNAME   ns1
    b2b             IN      CNAME   ns1
    intranet        IN      CNAME   ns1