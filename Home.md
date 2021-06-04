# Contenidos para la asignatura

## Enlaces interesantes para lectura previa a las clases

- Comandos de CLI de MySQL: http://g2pc1.bu.edu/~qzpeng/manual/MySQL%20Commands.htm
- Comandos de CLI habituales en shell Linux: https://www.tecmint.com/linux-commands-cheat-sheet/
- Función de grupos de seguridad Openstack. https://www.mirantis.com/openstack-portal/express-openstack-portal/manage-openstack-security-groups-via-horizon/ 
- Función de Firewall Openstack .https://wiki.openstack.org/wiki/Neutron/FWaaS/HowToInstall
- Función de LBaaS Openstack. http://index-of.es/Networking/Server%20Load%20Balancing.pdf  y https://docs.openstack.org/mitaka/networking-guide/config-lbaas.html
- Función de VPNaaS Openstack. https://www.mirantis.com/blog/mirantis-openstack-express-vpn-service-vpnaas-step-step/

## Videos para revisar antes de las clases de prácticas

- Como conectarse al entorno de prácticas. https://213.236.4.181:16444/index.php/s/OoNXTR40G8TkQjr
- Práctica 1. 
   - Ejercicio 1. https://213.236.4.181:16444/index.php/s/CK5t3pzkf47tras
   - Ejercicio 2. https://213.236.4.181:16444/index.php/s/XVmUedUa8rfT2KB
   - Ejercicio 3. https://213.236.4.181:16444/index.php/s/30ZL4ATvm7iavDk
   - Ejercicio 4. https://213.236.4.181:16444/index.php/s/3V4R13y1Fc5Hwgp
- Práctica 2.
   - Ejercicio 1. https://213.236.4.181:16444/index.php/s/x4ufQslI6Rnn0ry
   - Ejercicio 2. https://213.236.4.181:16444/index.php/s/CEvZafZDKLyyFsZ
   - Ejercicio 3. https://213.236.4.181:16444/index.php/s/xX8H8sEsVRABSSY
   - Ejercicio 4. https://213.236.4.181:16444/index.php/s/L246dabUa2knCee
   - Ejercicio 5. https://213.236.4.181:16444/index.php/s/QTfxKXLnxJORMig

## Slides de la asignatura

- Seminario sobre tecnología Cloud. 20/5/21. https://213.236.4.181:16444/index.php/s/TSFSjQLGyw7ctua
- Clase 1. Teoría. 28/05/21.
  - Bloque 0. Intro. https://213.236.4.181:16444/index.php/s/GP6QDVgvKCwZaD2
  - Bloque 1. Fundamentos Tecnología Cloud.https://213.236.4.181:16444/index.php/s/jIeuL6wLMOly404
  - Bloque 2. Relación tecnología-negocio.https://213.236.4.181:16444/index.php/s/ujvm3jwfB6JAE37
- Clase 2. Teoría. 29/05/21.
  - Bloque 3. Prestadores de servicio Cloud Computing. https://213.236.4.181:16444/index.php/s/15fIwpawSuv67wA
  - Bloque 4. Usuarios de servicios Cloud Computing. https://213.236.4.181:16444/index.php/s/HuoGQJ9c2pJf7QH
- Práctica 1. 4/6/21. Implantando Cloud Segura. https://213.236.4.181:16444/index.php/s/K7g054MQtFj6nHo
  - Versión Word de la práctica 1. https://213.236.4.181:16444/index.php/s/QO7OIKEYazxMxiM
  - Guion práctica 1. https://213.236.4.181:16444/index.php/s/BEyDm5deHtrNujr
- Práctica 2. 5/6/21. Usuario de servicios de Cloud. https://213.236.4.181:16444/index.php/s/biopxySOVIM1DL4
  - Versión Word de la práctica 2. https://213.236.4.181:16444/index.php/s/pUdJwxtOmPvG9J7
  - Guion práctica 2. https://213.236.4.181:16444/index.php/s/UtOqp8aPrYhWISU
## Enlaces interesantes para el futuro

- Guía de seguridad en Cloud de la CSA. https://213.236.4.181:16444/index.php/s/hkMZ2npJbkIa5zn
- Cloud Computing Security Risk Assesment. https://213.236.4.181:16444/index.php/s/V4eciW16i4TU37e

# TFM modulo seguridad cloud computing.

Este año he decidido tener a un alumno para TFM. El contenido del TFM es el siguiente:

* título del trabajo: /32 endpoint mobility in a multiple DC and L3 DCI environment with SONiC (Software for Open Networking in Cloud) using EVPN-BGP and Multi-VRF BGP multihomed environment.
* breve descripción del alcance, metodología y resultado (1 párrafo): This job would be desirable to be documented in English, as if student wants, can be published in WW Networking publications/events. The intent of this study is obtaining a /32 automated mobility for MAC addresses (VMs) type 2 routes within a stretched VLAN environment across DCI environment using EVPN-BGP and L3 /32 IP automated mobility (containers using Kubernetes/dockers with BGP at host deployment) using /32 BGP advertisement. The final goal is to have for every single endpoint, regardless is a VM or containerized service) the optimal N-S path due to DC location in every moment, that can be changed due to workload migration between DCs (disaster recovery, active-active load rebalancing and so on). Student should deploy a complete GNS3 simulated environment using SONiC images for switches and linux servers / virtual PCs in virtualized simulated environment and in this scenario should create a test framework for observing the desired results. Expected outcomes are:

    - Complete description and working basis regarding technologies used
    - Complete configuration detail and explanations about what and why for every matter
    - Test framework developed with expected results
    - Test results with  commitments observed in the testbed environment
    - Caveats & limitations observed
    - Improvement proposal for further scenarios

* Puntos clave en aspectos de seguridad:
    - Segmentation & isolation: multi-VRF definition & multitenancy
    - Visibility of shared resources: route leaking
    - QoS + ACLs
    - DCI encryption
    - MPBGP, EVPN and VxLAN infrastructure hardening


# algunas credenciales importantes para las prácticas:

 - credenciales del usuario del desktop de salto (la puede pedir al abrir el navegador Chrome): lab-client
 - pin de conexión al escritorio de salto: 062021

