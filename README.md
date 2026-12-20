# SENS Instrumentação · RV08.8

[Abra a interface](https://rostermann67.github.io/SENS-Instrumentacao/) em Chrome ou Edge com Web Serial. A RV08 foi desenvolvida sobre o [Gravador RV07.2](https://github.com/rostermann67/SENS-Gravador-Web/tree/03ca8af50fd08a887fdd376a07984cc3975fe424). A gravação pelo navegador precisa de acesso aos arquivos do site. O ESP32 configurado em modo local pode trabalhar sem internet e sem computador.

## Primeiro uso

1. Desconecte as cargas dos relés, faça backup e conclua os envios pendentes. Use uma placa de teste ESP32 clássica com 4 MB. O hardware físico ainda precisa ser validado.
2. Na Etapa 1, informe nome e serial, escolha o destino e habilite os sensores. O modo online continua como padrão e é obrigatório em sessão vinculada ao Supervisório.
3. Na Etapa 2, use o perfil M79, R4 ou R5 correspondente, mantendo a polaridade. Em placa compatível do Catálogo 2.18 com partição no_ota, atualize preservando dados e deixe a opção de apagar desmarcada. Instalar do zero apaga a memória. O diagnóstico legado não recebe os recursos RV08.
4. Grave a Etapa 3 e reinicie. A escolha do destino vale para a placa inteira. Confira o Monitor USB. Se desejar, feche o Monitor e configure o display na Etapa 4.
5. Em modo local, a rede e o Supervisório permanecem inativos. O Monitor USB apresenta leituras a cada cinco segundos. A placa não enfileira nem envia essas medições. A fila anterior e as credenciais continuam armazenadas. Para voltar ao envio, selecione SENS Plataforma, confira a URL, grave novamente a Etapa 3, reinicie e configure o Wi-Fi se necessário. Confira o destino dos dados pendentes antes de reconectar.

## Etapa 4 · Conteúdo de cada linha

Para usar textos ou linhas em branco, atualize para RV08.6 na Etapa 2 com o mesmo perfil e polaridade, preservando os dados. Escolha o display, confira o endereço e ajuste cada linha em **Conteúdo**. Use **Adicionar linha** para ocupar outras posições ou iniciar outra página. O LCD 1602 exibe duas linhas de 16 caracteres. O LCD 2004A e o OLED exibem quatro de 20.

- **Grandeza** mostra a medição ou o indicador. A rolagem move o nome e mantém o valor à direita.
- **Texto livre** aceita uma mensagem fixa que caiba na linha ou até 60 caracteres com rolagem lenta, normal ou rápida. Ajuste a pausa inicial de 0 a 10 segundos por linha. A prévia remove acentos. Evite os caracteres `|` e `~`.
- **Em branco** reserva a linha. Remover uma linha desloca as seguintes.

Para o LCD 1602, escolha a qualidade do ar na primeira linha e Texto livre na segunda. Digite “Laboratório de Eletrônica”, selecione Normal e clique em **Salvar display por USB**. Também é possível preencher todas as linhas com textos. As mensagens ficam na placa e não entram no envio de medições.

## OLED SSD1306 de 0,96″

Com a alimentação desligada, confira cada rótulo no módulo I²C compatível com 3,3 V. Conecte GND, VCC, SDA e SCL seguindo o [esquema](diagramas/ssd1306.svg) e os pinos da interface. Selecione OLED 128 × 64 e endereço 0x3C ou 0x3D. O painel aceita um display por vez, até 40 linhas, quatro por página. Configure o intervalo de 2 a 60 segundos e clique em **Salvar display por USB**. O equipamento guarda as linhas na memória. Regrave-as se trocar os sensores ou a ordem dos canais.

Em **Apresentação**, escolha valor e unidade ou indicador por limites. O intervalo inclui os extremos. Abaixo do mínimo aparece ABAIXO, acima do máximo aparece ACIMA e dentro aparece NA FAIXA. Essas classificações são locais. Os dados enviados no modo online mantêm os valores numéricos.

## MQ-135 · qualidade do ar

1. Na Etapa 1, informe o serial e cadastre o MQ-135 em volts com ID de até 20 caracteres. Abra **Conversores → Resposta e concentração · Família MQ → Qualidade do ar (MQ-135)**. Ative o indicador. Deixe as duas curvas em branco. Se já mediu a tensão de referência no ADC, informe o valor e clique em **Guardar referência**.
2. Para calibrar por USB pela primeira vez, escolha **Somente local**, guarde a configuração e use o firmware RV08.6. Quem já usa RV08.6 pode pular a Etapa 2.
3. Grave os sensores na Etapa 3 e reinicie a placa. Use o atalho **Após reiniciar · Calibrar MQ-135** para voltar ao conversor. Com o sensor estabilizado no ambiente de referência, clique em **Calibrar por USB · 60 s**. O Monitor USB permite acompanhar o indicador mesmo sem display.
4. Se usar display, na Etapa 4 pesquise **135** e clique em **MQ-135 · GAS_001 · Qualidade do ar** para abrir a linha. Ajuste o nome e o movimento e clique em **Salvar display por USB**. A opção **Tensão** exibe a leitura em volts. Ao mudar a referência, salve o display novamente. O indicador não altera a medição enviada à plataforma.

### Aquecimento estimado da família MQ

A interface RV08.8 usa o firmware RV08.6. No Monitor USB, selecione o canal e abra **Família MQ · Condições de operação**. O relógio considera que o sensor foi ligado com o ESP32. Se ligou depois, clique em **Contar a partir de agora**. Se já estava aquecido, marque a confirmação válida apenas nesta conexão. A confirmação é removida ao reconectar ou detectar reinício.

O tempo de rotina sugerido de 15 minutos pode ser ajustado de 1 a 2880 minutos e guardado neste navegador por equipamento, modelo, canal e interface. **Restaurar padrão** volta a 15 minutos. O temporizador não mede a temperatura do elemento. No primeiro uso do MQ-135, observe o condicionamento inicial de pelo menos 48 horas e confira a ficha do fabricante. No MQ-7 e MQ-9, confira o ciclo do aquecedor e a fase de leitura. O software não controla esses ciclos.

Em **Conversores → Qualidade do ar (MQ-135)**, marque **Sensor já aquecido** antes de clicar em **Calibrar automaticamente** ou durante a espera. Ao abrir a porta pelo botão de calibração, a confirmação só é aplicada depois de conferir o equipamento e o canal. Com o monitor conectado, a opção fica sincronizada nos dois painéis. A coleta de 60 segundos continua obrigatória para a calibração automática.

Se a tentativa de calibrar o MQ-135 ocorrer antes do tempo, o monitor fica aberto. Aguarde ou confirme o aquecimento prévio e clique novamente em calibrar. A coleta de 60 segundos verifica a estabilidade antes de gravar a referência. O valor manual continua disponível em Conversores.

### Estabilização e faixas opcionais

Com o Monitor USB aberto, acompanhe a tensão atual, mínima, máxima e média e o maior desvio absoluto percentual em relação à média dos últimos 60 segundos. O histórico reinicia após uma lacuna superior a 15 segundos. O sinal é considerado estável com pelo menos cinco leituras válidas cobrindo 40 segundos e desvio máximo até 5%. O aquecimento recomendado pelo fabricante continua necessário. Ao alimentar o módulo com 5 V, proteja a entrada do ESP32 com divisor adequado antes de ligar AO. Refaça a referência após mudar a montagem.

Em **Qualidade do ar (MQ-135) → Ajustar faixas (opcional)**, use dois percentuais inteiros crescentes de 1 a 255 e clique em **Guardar faixas**. Cada canal novo começa com 10% e 30%. Os valores ficam neste navegador por serial, ID, interface e pino. **Restaurar padrão** mantém a tensão de referência. Para aplicar ao LCD ou OLED, use firmware RV08.6 e salve novamente a Etapa 4. Com 20% e 50%, por exemplo, um desvio absoluto de 20% já é REGULAR e um de 50% já é RUIM. O ajuste não muda a calibração nem os dados enviados.

A coleta começa quando chega o primeiro pacote do sensor escolhido. Exige cinco novas amostras distribuídas por pelo menos 40 segundos. Leituras nulas ou desvios superiores a 5% da média invalidam a coleta. A referência anterior é mantida em caso de falha. Se o Monitor USB já estava aberto, feche-o antes de salvar o display. A referência do navegador é separada por serial, ID, interface e pino configurado. Recalibre após trocar o sensor ou o divisor. Limpar a referência no navegador não apaga a placa.

A prévia é ilustrativa. A placa mede o desvio absoluto da tensão em relação à referência. Por padrão, a resposta é BOA abaixo de 10%, REGULAR de 10% até menos de 30% e RUIM a partir de 30%. Uma leitura inválida aparece como dois traços. Temperatura e umidade interferem. Esta escala experimental não mede o IQAr nem certifica que o ambiente é seguro. Para dados online, use uma referência medida anteriormente e configure a rede na Etapa 5.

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
