# Servicio de Lista Negra de Correos

Este servicio permite agregar un correo electrónico a la lista negra global de la organización.

## Consulta de emails en blacklist

<table>
  <tr>
    <th>Campo</th>
    <th>Descripción</th>
  </tr>
  <tr>
    <td>Método</td>
    <td>Get</td>
  </tr>
  <tr>
    <td>Ruta</td>
    <td>/blacklists/string:email</td>
  </tr>
  <tr>
    <td>Parámetros</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Encabezados</td>
    <td>Authorization: Bearer token</td>
  </tr>
  <tr>
    <td>Cuerpo</td>
    <td>
N/A
    </td>
  </tr>
</table>

## Respuestas

<table>
  <tr>
    <th>Código</th>
    <th>Descripción</th>
    <th>Cuerpo</th>
  </tr>
  <tr>
    <td>200</td>
    <td>Se ha consultado un correo de forma exitosa.</td>
    <td><pre><code>{
    "is_blocked": true,
    "blocked_reason": "Sequi quia et esse."
}<code><pre></td>
  </tr>
  <tr>
    <td>404</td>
    <td>No se ha encontrado el email en la lista</td>
    <td><pre><code>{
    "is_blocked": false,
    "blocked_reason": null
}</code><pre></td>
  </tr>
  <tr>
    <td>401</td>
    <td>El token de autorización es inválido o ha expirado.</td>
    <td>N/A</td>
  </tr>
</table>

## Notas generales

<ul>
  <li>Este endpoint requiere autenticación con un token Bearer.</li>
  <li>El campo <code>email</code> debe tener el formato correcto de un correo electrónico.</li>
  <li>El código 404 puede ocurrir si faltan campos o si los datos no cumplen con los formatos esperados.</li>
  <li>El código 401 se genera cuando el token de autorización no es válido o ha expirado.</li>
</ul>

