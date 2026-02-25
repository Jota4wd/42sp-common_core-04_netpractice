*Este projeto foi criado como parte do currículo da 42 por jose-cad.*

## Descrição

O **NetPractice** é um exercício prático introdutório aos conceitos básicos de redes de computadores. O objetivo é aprender a configurar endereços IP, conectar dispositivos através de roteadores e compreender o papel de um gateway em uma rede.

O projeto consiste em **10 exercícios (níveis)** realizados em uma interface de treinamento acessível pelo navegador. Em cada nível, um diagrama de rede não-funcional é apresentado, e o objetivo é ajustar as configurações disponíveis (endereços IP, máscaras de sub-rede, rotas) até que a rede funcione corretamente.

## Instruções

### Como executar a interface de treinamento

1. Faça o download do arquivo disponibilizado na página do projeto na intranet da 42.
2. Extraia os arquivos em qualquer pasta de sua preferência.
3. Abra o arquivo `index.html` no seu navegador.
4. Insira seu login da intranet no campo indicado e clique em **Start!**.
5. Selecione um nível e leia o objetivo com atenção.
6. Modifique os campos editáveis (não sombreados) para corrigir a configuração da rede.
7. Use o botão **[Check again]** para verificar se sua solução está correta.

### Como exportar e submeter as configurações

- Após completar cada nível com sucesso, clique no botão **[Get my config]** para exportar o arquivo de configuração daquele nível.
- **Não avance para o próximo nível sem exportar a configuração atual.**
- Os logs na parte inferior da página podem ajudar a identificar erros, como gateways faltando ou endereços IP inválidos.

### Requisitos de submissão

A submissão deve conter **10 arquivos de configuração exportados**, um por nível, nomeados `level1.json`, `level2.json`, ..., `level10.json`. Todos os arquivos devem estar na **raiz do repositório**.

> ⚠️ É obrigatório inserir seu login da intranet na interface antes de exportar os arquivos. O sistema usa o login para gerar sua configuração pessoal.

## Recursos

Este projeto aborda os seguintes conceitos de redes de computadores:

- **Endereçamento TCP/IP** — como os endereços IP são estruturados e atribuídos a dispositivos em uma rede.
- **Máscara de sub-rede (Subnet mask)** — como determinar quais dispositivos pertencem à mesma rede.
- **Gateway padrão (Default gateway)** — o roteador responsável por encaminhar pacotes para redes externas.
- **Roteadores (Routers)** — dispositivos que interligam redes distintas e tomam decisões de roteamento.
- **Switches** — dispositivos que conectam múltiplos dispositivos dentro de uma mesma rede local.
- **Tabelas de roteamento (Routing tables)** — estruturas que definem para onde os pacotes devem ser enviados.
- **Camadas OSI** — modelo de referência que descreve como dados trafegam entre dispositivos em uma rede.

### Referências

- [RFC 791 – Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [Subnet Calculator](https://www.subnet-calculator.com/)
- [Hardware Redes Brasil](https://youtu.be/0XnjQac4jP8?si=7_y1-QNFNbHBHIHG)

### Uso de IA

A Inteligência Artificial foi utilizada para:

- Auxiliar na compreensão de conceitos de redes como sub-redes, máscaras e tabelas de roteamento.
- Esclarecer terminologia técnica e dúvidas sobre o funcionamento de roteadores e switches.
