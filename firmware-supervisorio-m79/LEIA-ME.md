# Gravador Web · Supervisório M79

Use **Atualizar para Supervisório** para uma placa ESP32 clássica de 4 MB com CATÁLOGO 2.18 e partição no_ota. O manifesto grava somente a aplicação no endereço 0x10000 e preserva NVS, identidade, configurações e dados. Mantenha a opção de apagar dados desmarcada.

O perfil usa GPIO26, ativo em nível alto. Confira se o GPIO26 está livre e teste primeiro com a carga desconectada. Se o pino estiver reservado no catálogo, o firmware bloqueia o acionamento.

1. Na plataforma já implantada, gere a chave para o serial existente em **SENS → Supervisório → Gerar chave do ESP32**.
2. No Gravador, em **Monitor SENS**, abra a porta USB, expanda **Parear Supervisório M79**, cole a chave e clique em **Parear Supervisório**. Depois da confirmação, o ESP32 reinicia.
3. Na planilha, use **Configurar controle** e depois **Abrir / atualizar**. Confira o estado reportado pela placa com uma carga de bancada adequada.

A imagem foi compilada com o fonte do Supervisório M79, Arduino ESP32 3.3.12, DIO/80 MHz, partição no_ota e ENABLE_ACTUATORS=1. Use o SupervisorioBoard.h desta pasta para reproduzir o perfil. A chave é personalizada após a gravação via USB.

[Fonte completo e validações da plataforma e do firmware](https://github.com/rostermann67/sens-platform-clean-core/tree/codex/m79-supervisorio/entregas/SENS_M79_SUPERVISORIO)
