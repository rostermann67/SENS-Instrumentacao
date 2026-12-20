# SENS Instrumentação · RV08.2

[Abra a interface](https://rostermann67.github.io/SENS-Instrumentacao/) em Chrome ou Edge com Web Serial. A RV08 foi desenvolvida sobre o [Gravador RV07.2](https://github.com/rostermann67/SENS-Gravador-Web/tree/03ca8af50fd08a887fdd376a07984cc3975fe424). A gravação pelo navegador precisa de acesso aos arquivos do site. O ESP32 configurado em modo local pode trabalhar sem internet e sem computador.

## Primeiro uso

1. Desconecte as cargas dos relés, faça backup e conclua os envios pendentes. Use uma placa de teste ESP32 clássica com 4 MB. O hardware físico ainda precisa ser validado.
2. Na Etapa 1, informe nome e serial, escolha o destino e habilite os sensores. O modo online continua como padrão e é obrigatório em sessão vinculada ao Supervisório.
3. Na Etapa 2, use o perfil M79, R4 ou R5 correspondente, mantendo a polaridade. Em placa compatível do Catálogo 2.18 com partição no_ota, atualize preservando dados e deixe a opção de apagar desmarcada. Instalar do zero apaga a memória. O diagnóstico legado não recebe os recursos RV08.
4. Grave a Etapa 3 e reinicie. A escolha do destino vale para a placa inteira. Confira o Monitor USB. Se desejar, feche o Monitor e configure o display na Etapa 4.
5. Em modo local, a rede e o Supervisório permanecem inativos. O Monitor USB apresenta leituras a cada cinco segundos. A placa não enfileira nem envia essas medições. A fila anterior e as credenciais continuam armazenadas. Para voltar ao envio, selecione SENS Plataforma, confira a URL, grave novamente a Etapa 3, reinicie e configure o Wi-Fi se necessário. Confira o destino dos dados pendentes antes de reconectar.

## OLED SSD1306 de 0,96″

Com a alimentação desligada, confira cada rótulo no módulo I²C compatível com 3,3 V. Conecte GND, VCC, SDA e SCL seguindo o [esquema](diagramas/ssd1306.svg) e os pinos da interface. Selecione OLED 128 × 64 e endereço 0x3C ou 0x3D. O painel aceita um display por vez, até 40 linhas, quatro por página. Configure o intervalo de 2 a 60 segundos e clique em **Salvar display por USB**. O equipamento guarda as linhas na memória. Regrave-as se trocar os sensores ou a ordem dos canais.

Em **Apresentação**, escolha valor e unidade ou indicador por limites. O intervalo inclui os extremos. Abaixo do mínimo aparece ABAIXO, acima do máximo aparece ACIMA e dentro aparece NA FAIXA. Essas classificações são locais. Os dados enviados no modo online mantêm os valores numéricos.

## MQ-135

Na RV08.2, o movimento também funciona em **MQ-135 · variação do ar** e **Indicador por limites**. Atualize o firmware do mesmo perfil na Etapa 2 preservando os dados. A opção de apagar deve ficar desmarcada. Não use a instalação do zero em placas com dados a preservar.

Na Etapa 4, escolha **Movimento do nome** e a pausa inicial. No LCD 1602 experimente velocidade Normal e pausa de 2 segundos. O nome só se move quando ultrapassa o espaço livre. Com movimento ativado e nome em branco, o MQ-135 mostra “Qualidade do ar”. Para indicadores o nome aceita até 40 caracteres. A leitura ou o estado permanece visível. Clique em **Salvar display por USB**. A opção Desativada mantém a apresentação estática. A configuração anterior continua funcionando sem movimento.

1. Cadastre o MQ-135 com ID de até 20 caracteres, escolha a entrada, grave o modo local na Etapa 3 e reinicie. Aguarde a estabilização em ambiente ventilado.
2. Em **Resposta e concentração · Família MQ**, abra **Qualidade do ar (MQ-135)** no canal desejado. As duas curvas anteriores podem ficar em branco.
3. Clique em **Calibrar automaticamente · 60 s** e escolha a porta USB. A coleta começa com o primeiro pacote do canal. O navegador precisa de cinco novas amostras em pelo menos 40 segundos. Zero ou desvio acima de 5% da média invalida a coleta e preserva a referência anterior. O monitor aberto pela calibração fecha ao terminar. Se já estava aberto, feche-o antes de gravar o display.
4. Se já mediu a referência, digite a tensão ADC em volts e clique em **Guardar referência**. A calibração automática já salva a média. A referência é local ao navegador, serial, canal e entrada configurada. Confira se o pino configurado corresponde à placa.
5. Clique em **Usar no display → Etapa 4**. Confira modelo e endereço, depois clique em **Salvar display por USB**. O indicador também recupera a referência quando escolhido na lista de apresentação. Após trocar sensor, pino ou divisor, refaça a calibração e grave novamente o display.

O Monitor apresenta a variação com sinal. O display compara a magnitude da variação com a referência. Abaixo de 10% mostra ESTAVEL, de 10% até menos de 30% mostra ALTERADO e a partir de 30% mostra VAR. ALTA. São faixas experimentais da tensão. Temperatura e umidade influenciam o resultado. Não use para decidir se o ar é seguro ou para medir IQAr ou ppm. Recalibre e regrave o display após trocar sensor, entrada ou divisor. Limpar a referência do navegador não apaga a da placa.

## LCD 2004A e 1602

Catálogo 2.18 com BUFFER-R03 e LCD 20 × 4 via PCF8574T. Todos os perfis incluem o driver, desativado inicialmente. A configuração do LCD usa uma gravação USB separada.

1. Para atualizar uma placa ESP32 clássica de 4 MB com a partição no_ota do Catálogo 2.18, faça backup e conclua os envios pendentes. Desconecte as cargas. Mantenha o perfil e a polaridade da placa. No M79 use **Atualizar — Preservar dados**. Para quatro relés use o botão R4 ou R5 correspondente à montagem. Mantenha a opção de apagar desmarcada. Instalar do zero apaga a memória.
2. Após configurar sensores e pinos, conclua a Etapa 3. Reinicie e abra a **Etapa 4**. Selecione endereço, intervalo e linhas, depois clique em **Salvar display por USB**. A porta pode reiniciar a placa. A confirmação indica gravação na NVS. A seleção inicial do painel é um exemplo.
3. Confira a leitura no display. Cada página mostra quatro medições no 2004A ou duas no 1602. Leituras inválidas aparecem como dois traços. Para retirar o recurso, use **Desativar por USB** antes de desconectar.

Com a placa desligada, confira a orientação do pino 1 e a pinagem do adaptador. Para conjuntos de 5 V, use conversor bidirecional I²C de 3,3 V para 5 V e terra comum. Confira SDA e SCL gravados (padrão GPIO21 e GPIO22) e o endereço livre entre 0x20 e 0x27. O endereço inicial é 0x27. Evite 0x23 com BH1750.

O histórico anterior do LCD está no repositório do Gravador. A validação incluiu compilação, testes simulados e inspeção de arquivos. Falta a validação em equipamento físico.

## Seleção de linhas

O painel fica na Etapa 4. As opções acompanham as medições habilitadas. O painel sugere até quatro linhas até a primeira edição. Desmarcar um sensor remove suas linhas do formulário. Para aplicar a mudança à placa, salve o LCD por USB novamente. Se retirar todas as linhas, use Desativar por USB.

A prévia usa números de exemplo. O firmware atualizado mostra `Temp DHT22 25.4°C` e `UR DHT22 68.2%`. O símbolo de grau usa o código 0xDF do HD44780 A00 e pode variar conforme a ROM do display. As oito posições do modo DS18B20 AUTO são possíveis sondas, sem detecção pelo navegador. pH, solo e turbidez exigem calibração para exibir valores convertidos. A tensão está disponível mesmo sem calibração.

## Formato personalizado por linha

Atualize o firmware no perfil correto e abra o painel LCD abaixo do catálogo. Escolha a medição antes de editar os campos. Nome e unidade vazios usam o padrão. A precisão aceita de zero a cinco casas ou o padrão do sensor. Os campos são independentes por linha e a troca de medição restaura os padrões daquela linha. A unidade é somente um rótulo. Os valores e as unidades da plataforma permanecem inalterados.

A prévia indica a ocupação das 20 colunas com um valor de exemplo. Por exemplo, escolha Pressão BMP180, digite Pressão bar, mantenha hPa e selecione zero casas. A prévia mostra `Pressao bar 1013 hPa`. Acentos são normalizados. Use ° para o grau. Se a leitura real crescer, o nome é abreviado antes de se perder o valor. Use Salvar display por USB e aguarde a confirmação. A configuração continua no ESP32 quando desligado, mas o navegador não a relê.

O botão de ligações no título do painel mostra um [esquema ilustrativo](diagramas/lcd2004a.svg) adaptado da referência enviada, com conversor de nível bidirecional. Confira os GPIOs exibidos na janela e as etiquetas do adaptador antes da montagem.
