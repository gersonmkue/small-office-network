\# Incident report — Incorrect default gateway



\- Síntoma: PC0 no alcanzaba PC1 ni PC2 (100 % de pérdida).

\- Diagnóstico: el ping al router local 192.168.10.1 respondió 4/4.

\- Causa: ipconfig mostró el gateway incorrecto 192.168.10.254.

\- Solución: restaurar el gateway de PC0 a 192.168.10.1.

\- Verificación: el ping a PC2 respondió 4/4, sin pérdida.



La incidencia se simuló en una copia independiente del laboratorio.

