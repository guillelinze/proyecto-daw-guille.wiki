# Arquitectura del Sistema

La aplicación web se comunica con el servidor LDAP mediante la clase LdapConnector.

## Flujo de autenticación
1. El usuario introduce usuario y contraseña en login.php
2. PHP construye el DN según la OU
3. Se realiza un ldap_bind contra el servidor
4. Si es correcto, se permite el acceso

## Componentes
- Servidor OpenLDAP
- Aplicación PHP
- Navegador del usuario
