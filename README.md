# offensive-sec-osint-writeups
Documentation, write-ups, and passive OSINT case notes in offensive security and threat analysis.

# Investigacion OSINT - Suplantacion de Empresa

Hola, soy Oscar. Fui victima de una estafa de suplantacion de empresa. llamada verdo.id 

Se hicieron pasar por una empresa real para ganar mi confianza
y hacerme caer en ingenieria social.

Este repo documenta mi investigacion OSINT del caso.
Mi objetivo es entender como operan y ayudar a que otros no caigan.

## Caso en investigacion
Tipo: Suplantacion de empresa / Phishing
Metodo: Contacto por TikTok / Telegram
Estado: En investigacion



<img width="1887" height="932" alt="image" src="https://github.com/user-attachments/assets/b37e5ff0-0098-4579-bc27-14a6a895991a" />

MODUS OPERANDI - FASE DE ENGANCHELos atacantes utilizan la plataforma TikTok como primer punto de contacto. Su objetivo principal son hombres, a quienes comienzan a seguir y con quienes entablan conversación. No es un contacto rápido. Es un proceso largo y calculado

1. Seguimiento y primer contacto
Te siguen en TikTok y empiezan a hablarte normal, como si fuera amistad.

2. Conversación diaria
Hablan contigo diario, durante meses. Te preguntan cómo estás, de tu trabajo, de tu vida. Te hacen sentir que te conocen.

3. Generación de confianza
Después de meses hablando diario, ya generaste confianza. Ya sientes que es una persona real, que te quiere ayudar, que es tu amiga o incluso un vinculo amoroso.

4. Introducción de la plataforma
Cuando ya confías totalmente, es cuando te empiezan a hablar de una plataforma de disque generar ingresos. Te dicen que es fácil, que ellos ya ganan, que te van a ayudar a ganar también.

<img width="421" height="127" alt="image" src="https://github.com/user-attachments/assets/5c4fa0ed-9677-4b89-9e00-0a7588574ed9" />


ingresos La app que usaban:
Usaban esta app para que tú pudieras rentar algún patín de la empresa y la empresa lo ponía a tu nombre y disque los desplazaba por los Estados Unidos y parte de Europa. Generabas ingresos depositando una cantidad de dinero para echarlos a andar.Al principio sí ganabas una poca cantidad y podías retirar una vez que se acababa el alquiler. Dado que la app provenía de la Play Store o de iOS, generaba aún más confianza.

<img width="1600" height="763" alt="image" src="https://github.com/user-attachments/assets/6200536b-dfea-4af4-8adf-14bf8d7d3235" />



De igual manera usaban Telegram para que las víctimas se sintieran más en confianza y siguieran depositando dinero.Después de que la víctima ya había depositado, la pasaban a un grupo de Telegram donde supuestamente había más personas ganando dinero con la plataforma. Ahí subían capturas de supuestos retiros, mensajes de agradecimiento y de que sí estaba funcionando.El administrador dejó claro que los miembros del grupo no podrían hablarse entre sí. Decía que era por reglas del grupo, pero en realidad era para que no detectaran el modus operandi. Si las víctimas hubieran podido hablarse, se hubieran dado cuenta de que a todas les decían lo mismo, que las ganancias eran falsas y que nadie podía retirar en realidad.De esa forma, el grupo no era para ayudar, sino para mantener la confianza y hacer que siguieran depositando más dinero

<img width="1237" height="915" alt="image" src="https://github.com/user-attachments/assets/ef8efadc-3ebf-46f5-b951-10da7949dcf2" />
<img width="1241" height="903" alt="image" src="https://github.com/user-attachments/assets/956d7e38-849c-48bf-b2ee-2ce66e996e84" />


Las víctimas depositaban USDT por la red TRON dentro de la app VERDO. La app mostraba un saldo falso para hacer creer que el depósito había caído, pero en realidad los fondos eran enviados a una billetera de paso controlada por los estafadores.

 <img width="448" height="937" alt="image" src="https://github.com/user-attachments/assets/06de8430-472b-478e-89e0-3c9f4fd077d0" />

<img width="1872" height="772" alt="image" src="https://github.com/user-attachments/assets/174f2461-1864-4b74-9263-25ec823229ec" />
