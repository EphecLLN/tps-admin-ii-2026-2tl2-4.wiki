# Etapes a suivre pour créé son service DNS
## Infrastructure : 
pour commencer, nous allons créé un dossier de travail et y mettre nos sous dossiers pour nos config et zones.
```sh
mon-DNS
└ config
  named.conf
└ zones
  l2-4.ephec-ti.be
```

***

## Créé un container bind : 
`docker run -d --name=dns -p 53:53/udp -p 53:53/tcp internetsystemsconsortium/bind9:9.18`

## Config pour named.conf : 
```bash
options { 
    directory "/var/cache/bind"; 
    version statement for security to avoid hacking known weaknesses // if the real version number is revealed version "not currently available"; 
    allow-query { any; }; 
    allow-query-cache { none; }; 
    recursion no; 
};

zone ".ephec-ti.be." { type master; file "/etc/bind/.zone"; allow-transfer { none; }; };
```