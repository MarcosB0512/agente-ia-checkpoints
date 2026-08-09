# agente-ia-checkpoints

Pre\_-Entregas



\# Checkpoint 4 - Sincronización del Cerebro Agéntico con Ecosistemas de Negocio



\## Nota sobre autenticación de HubSpot



La integración con HubSpot se implementó usando \*\*Private App con Access Token\*\* 

en lugar de OAuth2 estándar. Esta decisión responde a que, al momento de esta 

entrega, HubSpot deprecó el flujo clásico de "aplicaciones privadas anteriores" 

para nuevas cuentas, empujando a los desarrolladores hacia alternativas como 

Private Apps con token o su nueva plataforma de desarrollo basada en CLI.



El App Token cumple el mismo principio de seguridad que exige la consigna:

\- Autenticación mediante credencial única y no compartida (no usuario/contraseña).

\- Scopes acotados explícitamente a `crm.objects.contacts.read` y 

&#x20; `crm.objects.contacts.write` — sin acceso a otros objetos del CRM (deals, 

&#x20; companies, etc.), cumpliendo el principio de mínimo privilegio.

\- El token se gestiona como credencial cifrada dentro de n8n, no expuesto en 

&#x20; el JSON exportado.



En un entorno productivo real, se recomendaría evaluar la migración al nuevo 

flujo OAuth2 de HubSpot (Developer Platform 2025.2/2026.03) cuando esté 

estabilizado, para aprovechar refresh tokens automáticos y revocación granular.



\## Scopes/permisos configurados por integración



\- \*\*Gmail:\*\* lectura de mensajes (Trigger) + gestión de borradores (Create Draft). 

&#x20; Sin permisos de eliminación ni administración de cuenta.

\- \*\*HubSpot:\*\* `crm.objects.contacts.read`, `crm.objects.contacts.write`.

\- \*\*Slack:\*\* `chat:write`, `channels:read` (Bot Token Scopes).

