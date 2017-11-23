RESTfulWS Wiki (Mario Fernando Bravo Coronilla 2673171)
Evidencia Final Computación Avanzada en Java Grupo 601 Agosto-Diciembre 2017

Este proyecto es un RESTful Web Services basado en un servidor de consulta de archivos, carga y descarga, el cuál se encuentra subdividido en diversos recursos con diferentes métodos HTTP, estos recursos son: 

   Recurso     Mapping             Descripción                                   Métodos
1. File--------/api/v1/file--------Subir, bajar, borrar archivos-----------------GET, POST, DELETE, OPTIONS
2. Directory---/api/v1/directory---Listar archivos en directorio-----------------GET, OPTIONS
3. Notify------/api/v1/notify------Crear y listar notificaciones-----------------GET, POST, OPTIONS
4. User--------/api/v1/user--------Crear, listar, actualizar y borrar usuarios---GET, POST, PUT, DELETE, OPTIONS
5. Index-------/api/v1-------------Listar recursos de la api---------------------GET


