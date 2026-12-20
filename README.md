# SENS Instrumentação

Evolução do [SENS Gravador Web](https://github.com/rostermann67/SENS-Gravador-Web/tree/03ca8af50fd08a887fdd376a07984cc3975fe424), base RV07.2. Use index.html por HTTPS ou localhost em navegador com Web Serial. As configurações locais desta interface são separadas das do Gravador. Confira os dados antes de gravar.

## MQ-135 no Monitor USB

Selecione o canal em Ajuste básico · Família MQ e inicie a calibração com o sensor estabilizado. Em 60 segundos são necessárias cinco ou mais leituras novas distribuídas por pelo menos 40 segundos. O filtro experimental rejeita zeros e desvios superiores a 5% da média. Em caso de falha, a referência anterior permanece salva. A variação é 100 × (tensão atual / média − 1). O navegador guarda a referência por dispositivo, canal, modelo e tipo de entrada. Recalibre após mudar a montagem. A leitura não determina segurança do ar.

O firmware original continua exigindo a configuração da SENS Plataforma na interface. Operação autônoma sem URL, seleção de envio por sensor e OLED SSD1306 dependem de uma nova versão do firmware. O indicador acima é exclusivo do navegador.

## LCD 2004A e 1602

Catálogo 2.18 com BUFFER-R03 e LCD 20 × 4 via PCF8574T. Todos os perfis incluem o driver, desativado inicialmente. A configuração do LCD usa uma gravação USB separada.

1. Para atualizar uma placa ESP32 clássica de 4 MB com a partição no_ota do Catálogo 2.18, faça backup e conclua os envios pendentes. Desconecte as cargas. Mantenha o perfil e a polaridade da placa. No M79 use **Atualizar — Preservar dados**. Para quatro relés use o botão R4 ou R5 correspondente à montagem. Mantenha a opção de apagar desmarcada. Instalar do zero apaga a memória.
2. Após configurar sensores e pinos, conclua a Etapa 3. Volte ao **Catálogo de sensores → Recurso • Display LCD 2004A**. Selecione endereço, intervalo e linhas, depois clique em **Salvar LCD por USB**. A porta pode reiniciar a placa. A confirmação indica gravação na NVS. A seleção inicial do painel é um exemplo.
3. Confira a leitura no display. Cada página mostra quatro medições. Leituras inválidas aparecem como dois traços. Para retirar o recurso, use **Desativar por USB** antes de desconectar.

Com a placa desligada, confira a orientação do pino 1 e a pinagem do adaptador. Para conjuntos de 5 V, use conversor bidirecional I²C de 3,3 V para 5 V e terra comum. Confira SDA e SCL gravados (padrão GPIO21 e GPIO22) e o endereço livre entre 0x20 e 0x27. O endereço inicial é 0x27. Evite 0x23 com BH1750.

O histórico anterior do LCD está no repositório do Gravador. A validação incluiu compilação, testes simulados e inspeção de arquivos. Falta a validação em equipamento físico.

## Seleção de linhas

O painel LCD fica logo abaixo do catálogo. As opções acompanham as medições habilitadas. O painel sugere até quatro linhas até a primeira edição. Desmarcar um sensor remove suas linhas do formulário. Para aplicar a mudança à placa, salve o LCD por USB novamente. Se retirar todas as linhas, use Desativar por USB.

A prévia usa números de exemplo. O firmware atualizado mostra `Temp DHT22 25.4 °C` e `UR DHT22 68.2 %`. O símbolo de grau usa o código 0xDF do HD44780 A00 e pode variar conforme a ROM do display. As oito posições do modo DS18B20 AUTO são possíveis sondas, sem detecção pelo navegador. pH, solo e turbidez exigem calibração para exibir valores convertidos. A tensão está disponível mesmo sem calibração.

## Formato personalizado por linha

Atualize o firmware no perfil correto e abra o painel LCD abaixo do catálogo. Escolha a medição antes de editar os campos. Nome e unidade vazios usam o padrão. A precisão aceita de zero a cinco casas ou o padrão do sensor. Os campos são independentes por linha e a troca de medição restaura os padrões daquela linha. A unidade é somente um rótulo. Os valores e as unidades da plataforma permanecem inalterados.

A prévia indica a ocupação das 20 colunas com um valor de exemplo. Por exemplo, escolha Pressão BMP180, digite Pressão bar, mantenha hPa e selecione zero casas. A prévia mostra `Pressao bar 1013 hPa`. Acentos são normalizados. Use ° para o grau. Se a leitura real crescer, o nome é abreviado antes de se perder o valor. Use Salvar LCD por USB e aguarde a confirmação. A configuração continua no ESP32 quando desligado, mas o navegador não a relê.

O botão de ligações no título do painel mostra um [esquema ilustrativo](diagramas/lcd2004a.svg) adaptado da referência enviada, com conversor de nível bidirecional. Confira os GPIOs exibidos na janela e as etiquetas do adaptador antes da montagem.
