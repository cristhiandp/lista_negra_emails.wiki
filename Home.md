# Servicio de Lista Negra de Correos

Este servicio permite agregar un correo electrónico a la lista negra global de la organización.

## 1. Creación de emails en blacklist

<table>
  <tr>
    <th>Campo</th>
    <th>Descripción</th>
  </tr>
  <tr>
    <td>Método</td>
    <td>POST</td>
  </tr>
  <tr>
    <td>Ruta</td>
    <td>/blacklists</td>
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
      <pre><code>{
  "email": "ejemplo@correo.com",
  "app_id": "e1f019fd-5439-4a23-b55b-7be86206003c",
  "reason": "Spamming"  // Opcional
}</code></pre>
      <small><strong>Nota:</strong> El campo <code>reason</code> es opcional.</small>
    </td>
  </tr>
</table>

## 2. Respuestas

<table>
  <tr>
    <th>Código</th>
    <th>Descripción</th>
    <th>Cuerpo</th>
  </tr>
  <tr>
    <td>201</td>
    <td>El correo se ha añadido con éxito a la lista negra.</td>
    <td><code>{ "message": "El correo ha sido bloqueado con éxito" }</code></td>
  </tr>
  <tr>
    <td>400</td>
    <td>Alguno de los campos no está presente o tiene un formato no válido.</td>
    <td><code>{ "message": "Solicitud invalida", "errors": { ... } }</code></td>
  </tr>
  <tr>
    <td>401</td>
    <td>El token de autorización es inválido o ha expirado.</td>
    <td>N/A</td>
  </tr>
</table>

## 3. Notas generales

<ul>
  <li>Este endpoint requiere autenticación con un token Bearer.</li>
  <li>El campo <code>email</code> debe tener el formato correcto de un correo electrónico.</li>
  <li>Se debe especificar la razón del bloqueo del correo.</li>
  <li>El código 400 puede ocurrir si faltan campos o si los datos no cumplen con los formatos esperados.</li>
  <li>El código 401 se genera cuando el token de autorización no es válido o ha expirado.</li>
</ul>

