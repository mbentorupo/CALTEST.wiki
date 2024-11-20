**Prueba de Seguridad Qualys SSL Labs**

La prueba de seguridad SSL/TLS de la web “www.upo.es” se realizó utilizando la herramienta Qualys SSL Labs. Esta plataforma permite evaluar la configuración del protocolo SSL/TLS, identificar posibles vulnerabilidades y verificar la compatibilidad con diferentes clientes y dispositivos.

1)Resultados de la prueba
> 1.1)El certificado indica que la conexión al sitio es segura y autenticada.El sitio usa un certificado RSA 2048 bits firmado con el algoritmo SHA384withRSA, que es suficientemente seguro y es emitido por una autoridad confiable (GEANT OV RSA CA 4), la que está vigente hasta el 17 de septiembre de 2025. Esto asegura que el certificado no ha expirado ni está comprometido.

> 1.2)El servidor soporta protocolos modernos y seguros:
> > 1.2.1)TLS 1.3 y TLS 1.2: TLS 1.3 es la versión más segura del protocolo, eliminando vulnerabilidades presentes en versiones más antiguas.
> > 1.2.2)Protocolos inseguros como TLS 1.0, SSL 3 y SSL 2 no están habilitados, lo cual es positivo.

> 1.3)Los cifrados soportados incluyen:
> > 1.3.1)TLS_AES_128_GCM_SHA256 y TLS_AES_256_GCM_SHA384 para TLS 1.3, que son muy seguros.

1.4)El servidor no está afectado por las principales vulnerabilidades históricas:
> > 1.4.1)Heartbleed, POODLE, ROBOT, y BEAST están mitigados o no aplican.
> > 1.4.2)Soporte para Downgrade attack prevention (TLS_FALLBACK_SCSV) está habilitado, evitando ataques de tipo "downgrade".

2)Conclusión
> 2.1)El sitio utiliza un certificado válido y confiable.
> 2.2)El soporte de protocolos y cifrados modernos garantiza la seguridad de la conexión.
> 2.3)No se detectaron vulnerabilidades críticas conocidas.
> 2.4)La única posible mejora sería revisar los errores en la obtención de las listas de revocación (CRL).

Esto indica que la web tiene un nivel de seguridad alto, adecuado para proteger las comunicaciones y datos de los usuarios.

![Captura de pantalla 2024-11-19 175440](https://github.com/user-attachments/assets/e0a5df58-949e-478b-8c55-0c8e20310c59)
