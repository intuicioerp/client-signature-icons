# Cómo instalar tu firma de correo

Abre en el navegador el enlace de tu firma (con o sin aviso de privacidad):

- Rodolfo Cerda: https://intuicioerp.github.io/client-signature-icons/orchid/signatures/rodolfo-cerda.html
  (sin aviso: …/rodolfo-cerda-sin-aviso.html)
- Lety de los Santos: https://intuicioerp.github.io/client-signature-icons/orchid/signatures/lety-de-los-santos.html
  (sin aviso: …/lety-de-los-santos-sin-aviso.html)

## Outlook (Windows / Mac, nuevo Outlook y Outlook en la web)

1. En la página de tu firma pulsa **Ctrl+A** (Mac: **Cmd+A**) y luego **Ctrl+C** (Mac: **Cmd+C**).
2. En Outlook ve a **Configuración → Cuentas → Firmas** (en Outlook clásico: **Archivo → Opciones → Correo → Firmas**).
3. Crea una firma nueva, ponle nombre (por ejemplo "Orchid") y pega con **Ctrl+V** (Mac: **Cmd+V**).
4. Elige esa firma como predeterminada para mensajes nuevos y para respuestas, y guarda.

## Gmail

1. Copia la firma igual que en el paso 1.
2. En Gmail ve a **Configuración (rueda) → Ver todos los ajustes → General → Firma**.
3. Crea una firma nueva, pega y guarda los cambios al final de la página.

## Si algo no se ve bien

- Si las imágenes no aparecen al pegar, espera unos segundos: se cargan desde internet.
- No cambies el tamaño de los logos dentro del editor de firma.
- Si cambian tus datos, pide que actualicen la firma en lugar de editarla a mano.

## Outlook clásico de Windows: tus correos salen con muchos adjuntos (image001.png, image002.png…)

Outlook clásico guarda en tu PC una copia de las imágenes de la firma y las manda **incrustadas** en cada correo,
en lugar de dejar el enlace. El destinatario ve una lista de adjuntos `image0XX.png` (14 por firma) y, en una
respuesta, se multiplican: cada firma del historial citado vuelve a ir incrustada. La firma está bien; es un ajuste
de Outlook clásico. Dos formas de arreglarlo:

**A. Pasarte al Outlook nuevo (lo más fácil).** Activa el interruptor **Nuevo Outlook** arriba a la derecha,
vuelve a pegar la firma en **Configuración → Cuentas → Firmas** y elígela para mensajes nuevos y respuestas.
El Outlook nuevo deja las imágenes enlazadas.

**B. Seguir en Outlook clásico y que no incruste las imágenes.**

1. Cierra Outlook.
2. Pulsa **Windows + R**, escribe `regedit` y pulsa **Aceptar**.
3. Ve a `HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\Options\Mail`.
4. Clic derecho en el panel de la derecha → **Nuevo → Valor de DWORD (32 bits)**, nómbralo
   `Send Pictures With Document` y déjalo en `0`.
5. Abre Outlook, borra la firma de Orchid y vuelve a crearla pegándola desde el enlace (paso 1 de arriba).

En los dos casos, mándate un correo de prueba: no debe llevar adjuntos `image0XX.png`.

## Aviso de privacidad: ¿con o sin?

- **Con aviso**: el aviso va dentro de la firma, justo debajo de tus datos, en cada mensaje y en cada respuesta.
  Si el servidor de correo también lo añade solo, hay que desactivar el automático para que no salga dos veces.
- **Sin aviso**: solo tus datos. Úsala si dejan el aviso automático del servidor, que se añade al final de todo el
  mensaje (en una respuesta, debajo de todo el historial).

## En el celular

Outlook del celular no muestra bien esta firma: usa la versión para celular, ver [INSTALL-OUTLOOK-MOVIL.md](INSTALL-OUTLOOK-MOVIL.md).
