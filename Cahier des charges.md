# Résumé
## Objectifs :

Mettre en place une infrastructure sécurisé avec Docker, dans ce projet il faut mettre en place un Reverse Proxy qui va faire des redirections sur les bons services. Par exemple nous implémenterons un Wordpress et un Moodle, ces deux services seront accessible depuis le WAN et grâce au Reverse Proxy nous pourront y accéder grâce à une redirections. Deux machines clients seront des machines physique, l'une sera une machine Debian avec Docker dessus. Elle servira à déployer des Docker avec différents services nécessaires. Une partie sécurité sera aussi de mise puisqu'il faudra que les sites tels que le Moodle et Wordpress soit en HTTPS. Une double authentification sera aussi mise en place afin de renforcer encore plus la sécurité de notre infrastructure. Par la suite un Serveur CAS sera mis en place grâce à encore une fois Docker, le serveur servira à mettre plusieurs application a disposition des utilisateurs qui s'authentifieront à une LDAP. Il va donc falloir mettre en place une LDAP qui sera aussi une Docker.

## Technologies :

Windows 10, Debian 9,

## Plannification :
[[Planning CAS]]