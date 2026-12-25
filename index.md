# Política de privacidade do Driinng

**Vigência:** 24 de dezembro de 2026
**Contato:** dante.ernande@gmail.com

O Driinng é um app de triagem de chamadas: ele decide, no seu aparelho, se uma ligação toca, é silenciada ou é rejeitada. Esta política explica quais dados o app usa, o que fica no aparelho e o que vai para o servidor.

**Resumo**

- A triagem acontece toda no seu aparelho, sem internet.
- Seus contatos, seu histórico de chamadas e seu número de telefone **nunca saem do aparelho** por conta própria do app (veja a seção 2.4 sobre os botões que você pode tocar).
- O app não tem anúncios, não inclui ferramentas de análise ou de rastreamento próprias e não vende nem compartilha dados. (A biblioteca de compras do Google Play, usada só para o Driinng Pro, segue a política do Google; veja a seção 2.3.)
- A conexão com o servidor serve para duas coisas: **baixar** a lista de números denunciados pela comunidade e, **só se você ligar** "Contribuir com a comunidade", **enviar** suas respostas ao "Era spam?".

---

## 1. Dados que ficam só no aparelho

| Dado | Para que serve | Por quanto tempo |
|---|---|---|
| **Contatos** (permissão de contatos) | Saber se quem está ligando está na sua agenda e se é favorito, porque as regras dependem disso. O app consulta só o número que está ligando; não copia a agenda. | Não é guardado pelo app |
| **Histórico do Driinng** (número, horário, decisão e motivo de cada chamada que passou pela triagem, e o nome que a operadora enviar junto com o número, quando enviar) | Mostrar o histórico, as estatísticas e o mapa, e detectar repetição ou rajadas de ligações | 90 dias; você pode apagar antes em Ajustes → Limpar histórico |
| **Suas listas** de bloqueados e permitidos | Aplicar suas regras | Até você remover |
| **Nomes que você dá aos números** ("Dar nome" na ficha) | Mostrar o nome no histórico e nos avisos | Até você apagar o nome |
| **Suas respostas ao "Era spam?"** | Bloquear o número ("Sim") ou tirá-lo das regras automáticas ("Não") | Até você desinstalar o app ou limpar os dados |
| **Seu número** (opcional, informado em Ajustes) | Detectar números parecidos com o seu | Até você remover |
| **Cópia da lista da comunidade** | Decidir chamadas sem precisar de internet | Atualizada diariamente |

O app não lê o registro de chamadas do sistema nem as suas mensagens SMS. Os dados do app também não entram no backup automático do Android.

## 2. Dados que vão para o servidor

O servidor do Driinng usa o [Supabase](https://supabase.com) como provedor de banco de dados, com servidores em São Paulo (Brasil). A conexão é sempre criptografada (HTTPS).

### 2.1 Download da lista da comunidade (Driinng Pro; ligado por padrão para quem assina)

Uma vez por dia, só no Wi-Fi, o app baixa os números que **várias pessoas** denunciaram. Nesse download o app **não envia nenhum dado seu**. Como em qualquer acesso à internet, o provedor recebe tecnicamente o endereço IP da conexão e pode mantê-lo por pouco tempo em registros de acesso. O Driinng não usa esse endereço para nada.

Você pode desligar em **Ajustes → Comunidade → Usar a lista da comunidade**.

### 2.2 Envio das suas respostas (Driinng Pro; desligado por padrão)

Só acontece se você ligar **Ajustes → Comunidade → Contribuir com a comunidade**. Nesse caso, para cada resposta ao "Era spam?" dada **depois** de ligar a opção, o app envia:

- um **código (hash SHA-256)** do número que ligou para você, não o número em texto;
- a resposta: "era spam" ou "não era spam";
- a categoria, quando houver (por exemplo, "Golpe").

Para evitar abuso, cada instalação recebe um **identificador anônimo**, criado sem e-mail, telefone ou qualquer cadastro. Ele permite contar uma opinião por instalação e limitar o número de denúncias por dia. O identificador não está ligado ao seu nome, ao seu número de telefone nem ao seu aparelho.

**Sobre o hash, com franqueza:** ele impede que o número apareça em texto no servidor, mas não é um segredo forte. Existem poucos números de telefone possíveis, e quem tiver acesso ao banco conseguiria descobrir o número testando todas as combinações. O que o sistema protege de verdade é **quem denunciou**: as denúncias individuais não são públicas. Cada instalação só consegue ver as próprias.

**O que é público:** a lista consolidada, ou seja, o hash do número, uma pontuação e a categoria mais citada. Um número só entra nela depois de denunciado por **pelo menos 5 instalações diferentes**, e cada denúncia só conta depois que a instalação tem 48 horas. Alguns números (como os de serviços essenciais) podem ser protegidos e nunca entrar na lista. Denúncias mais antigas pesam menos e, depois de 180 dias, deixam de contar.

### 2.3 Compras do Driinng Pro

A assinatura e a compra única do Driinng Pro são feitas pelo **Google Play**, seguindo a política de privacidade do Google. Os dados de pagamento (cartão, Pix, nome, endereço) ficam com o Google: **o Driinng não recebe nenhum deles**. O app só consulta o Google Play para saber se há uma compra ativa nesta conta e guarda essa resposta (sim ou não) no aparelho. Nada sobre a compra é enviado ao servidor do Driinng. Para funcionar, a biblioteca de compras do Google Play, incluída no app, pode enviar ao Google dados técnicos sobre as compras e o funcionamento dela, conforme a política de privacidade do Google. O Driinng não tem acesso a esses dados.

### 2.4 Abrir um número no WhatsApp ou no Telegram

Na ficha de um número há os botões "Ver no WhatsApp" e "Ver no Telegram". **Só quando você toca** em um deles, o Android abre o link daquele serviço com o número no endereço, no app correspondente ou no navegador, e o serviço recebe o número conforme a política de privacidade dele. O Driinng não envia mensagem, não recebe resposta e não fica sabendo se o número tem conta.

### 2.5 Exportar o histórico

Em Histórico → Exportar, você pode gerar um arquivo PDF ou CSV com as chamadas do seu histórico (números, nomes, datas e decisões). O arquivo é criado no aparelho, na pasta que **você** escolher, e **não** é enviado ao Driinng. Ele só sai do aparelho se você compartilhar ou se a pasta escolhida for sincronizada por outro serviço (como um armazenamento em nuvem). Apagar o histórico no app não apaga os arquivos já salvos.

## 3. Por quanto tempo os dados ficam no servidor

- **Denúncias:** são apagadas automaticamente do servidor 180 dias depois da última atualização. Uma instalação anônima que fica sem nenhuma denúncia é apagada depois de 30 dias.
- **Identificador anônimo sem nenhuma denúncia:** apagado automaticamente depois de 30 dias.
- **Registros técnicos de acesso do provedor:** mantidos por pouco tempo, conforme as regras do Supabase.

## 4. Seus direitos (LGPD)

Você pode, a qualquer momento:

- **Parar de enviar:** desligue "Contribuir com a comunidade". Nada mais é enviado.
- **Apagar as denúncias já enviadas:** em Ajustes → Comunidade → Apagar minhas denúncias. Isso apaga do servidor todas as denúncias desta instalação e o identificador anônimo dela, e desliga o envio. A lista pública se ajusta em até 1 hora. Se não conseguir usar o botão, escreva para dante.ernande@gmail.com.
- **Apagar tudo do aparelho:** limpe os dados do app ou desinstale. O identificador anônimo é perdido junto, e as denúncias ligadas a ele deixam de poder ser associadas a você.

A base legal para o envio é o seu **consentimento**, dado quando você liga a opção e que pode ser retirado quando quiser. O download da lista se baseia no **legítimo interesse** de proteger você de ligações indesejadas, sem tratar dados seus.

## 5. Permissões do Android

| Permissão | Por quê |
|---|---|
| App de identificação de chamadas e spam (papel de triagem) | Decidir se cada chamada toca, é silenciada ou é rejeitada |
| Contatos | Diferenciar contatos de desconhecidos |
| Notificações | Avisar quando uma chamada foi barrada e perguntar "Era spam?" |
| Internet e estado da rede | Baixar a lista da comunidade (só no Wi-Fi) e, se você quiser, enviar respostas |
| Iniciar com o aparelho | Manter a atualização diária agendada depois de reiniciar |
| Compras no Google Play | Assinar ou comprar o Driinng Pro e saber se a compra está ativa |

## 6. Crianças

O Driinng não é direcionado a crianças e não coleta dados de crianças de forma intencional.

## 7. Mudanças nesta política

Se esta política mudar, a versão nova será publicada neste endereço com a nova data de vigência. Mudanças que ampliem o que é enviado ao servidor só valerão com um novo consentimento seu.

## 8. Contato

Dúvidas ou pedidos: dante.ernande@gmail.com.
