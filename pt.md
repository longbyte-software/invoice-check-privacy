# PageSafe PDF - Política de Privacidade

O PageSafe PDF ("PageSafe" na aplicação) chamava-se Invoice Check até à versão 1.0.1. É a mesma aplicação.

[English](README.md) · [Deutsch](de.md) · [Español](es.md) · [Français](fr.md) · [Italiano](it.md) · [Nederlands](nl.md) · [Polski](pl.md) · **Português** · [Tiếng Việt](vi.md) · [日本語](ja.md)

**Editor:** LongByte Software
**Última atualização:** 26 de dezembro de 2026
**Contacto:** longle.152.work@gmail.com

## Os seus ficheiros

O PageSafe abre e altera os seus PDFs, imagens e faturas no seu computador. Os ficheiros, o texto das páginas, as palavras-passe, os nomes dos ficheiros, os nomes das pastas, os nomes dos fornecedores, os montantes, os dados bancários e os números fiscais nunca são enviados para lado nenhum. A única exceção são os números fiscais nas duas verificações em linha descritas abaixo, se as ativar.

Alguns dados são guardados no seu computador, nas pastas próprias da aplicação (`com.invoicecheck.app` em `%APPDATA%` e `%LOCALAPPDATA%`):

- os dados bancários que escolheu considerar de confiança, por fornecedor, e os domínios de e-mail de onde vieram as faturas de confiança do fornecedor;
- os nomes dos fornecedores e os números, as datas e os totais das faturas que verificou, para detetar duplicados;
- as suas notas sobre chamadas a fornecedores: data, número de telefone, pessoa, resultado e nota;
- quantos ficheiros verificou este mês (plano Gratuito), com um código curto para cada ficheiro em vez do nome;
- as suas definições, com o nome que escreveu para os relatórios, se existir;
- em quantos dias a aplicação foi útil e quando pediu uma classificação pela última vez;
- os caminhos dos últimos ficheiros abertos (mostrados como ficheiros recentes; pode limpar a lista);
- as assinaturas que criou (como imagens, para as poder usar de novo; pode remover cada uma na aplicação);
- as páginas que digitalizou e ainda não guardou como PDF, com a ordem, as rotações e os recortes, para que uma falha não as faça perder (na pasta `scans`). São eliminadas quando guarda o PDF ou elimina a digitalização;
- o último digitalizador e as últimas definições de digitalização que usou, e os digitalizadores que adicionou por endereço;
- cópias dos anexos de faturas de e-mails que verificou, para que possam ser apresentados. São eliminadas na próxima vez que a aplicação for iniciada;
- um registo de erros (ver abaixo).

Ao desinstalar a aplicação, estas pastas são removidas. Os ficheiros que guardou, uma pasta partilhada e o ícone no seu ambiente de trabalho permanecem até os eliminar.

## Registo de erros

Quando algo corre mal, a aplicação escreve uma linha num pequeno ficheiro no seu computador (`crash.log`): a hora, a versão da aplicação, o local no programa e a mensagem de erro. Os caminhos de ficheiros, o texto entre aspas duplas e os endereços de e-mail são removidos das mensagens da interface da aplicação. A aplicação nunca envia este ficheiro. "Copiar registo" ("Copy error log"), nas Definições, copia as últimas linhas, com a sua versão do Windows, para que as possa colar numa mensagem para nós, se quiser.

## Ícone no ambiente de trabalho e área de transferência

No primeiro arranque, a aplicação da Microsoft Store coloca uma única vez o seu ícone no ambiente de trabalho. Pode eliminá-lo ou desativá-lo nas Definições.

A aplicação só copia texto para a área de transferência quando escolhe copiar algo. Não lê a área de transferência por si própria. Não utiliza o microfone nem a câmara.

## Digitalização

A digitalização funciona apenas entre o seu computador e o seu digitalizador. Enquanto a vista de digitalização está aberta, a aplicação pergunta ao Windows que digitalizadores estão instalados e pergunta à sua rede local que digitalizadores existem (um pedido mDNS normal, que os dispositivos da mesma rede podem ver). Depois comunica diretamente com o digitalizador que escolher, para ler o que ele consegue fazer, iniciar a digitalização e receber as páginas.

A aplicação liga-se apenas a endereços da sua rede local. Recusa endereços da internet. As páginas digitalizadas vão do digitalizador para o seu computador e para mais lado nenhum. Antes de abrir a vista de digitalização, a aplicação não procura digitalizadores.

## Verificação de IVA em linha (opcional, desativada por predefinição)

Se ativar, nas Definições, a opção "Verificar números de IVA da UE em linha (VIES)" ("Check EU VAT numbers online (VIES)"), a aplicação envia os números de IVA que encontra numa fatura para o serviço VIES da Comissão Europeia, para verificar se estão registados. Não é enviado mais nada: nenhum ficheiro, nenhum montante, nenhum dado bancário. Consulte a [declaração de privacidade do VIES](https://ec.europa.eu/taxation_customs/vies/).

## Verificação de ABN em linha (opcional, desativada por predefinição)

Se ativar, nas Definições, a opção "Verificar ABN australianos em linha (ABN Lookup)" ("Check Australian ABNs online (ABN Lookup)"), a aplicação envia os Números de Empresa Australianos (Australian Business Numbers) que encontra numa fatura para o serviço ABN Lookup do Australian Business Register, para verificar se estão ativos e a quem pertencem. Não é enviado mais nada. Consulte as [informações de privacidade do ABN Lookup](https://abr.business.gov.au/).

## Aspeto das faturas

Para avisar quando uma fatura tem um aspeto diferente das anteriores de um fornecedor, a aplicação guarda, por fornecedor, o nome do programa que criou cada fatura, os nomes dos tipos de letra e o tamanho do papel. Estes dados ficam na pasta da aplicação (ou na sua pasta partilhada), tal como os restantes dados do fornecedor.

## Linha de comandos (Pro)

A linha de comandos funciona como a aplicação: lê ficheiros no seu computador e apresenta ou guarda o resultado no seu computador. Não envia nada.

## Pasta partilhada (opcional)

Se escolher uma pasta partilhada nas Definições, os dados bancários de confiança, o histórico de faturas e as notas de contacto de confirmação são guardados nessa pasta, em vez de apenas neste computador. Quem puder abrir essa pasta pode lê-los. A aplicação não envia a pasta para lado nenhum; é o seu serviço de sincronização (por exemplo, o OneDrive) que o faz, ao abrigo dos seus próprios termos.

## Pasta vigiada (opcional, Pro)

Se escolher uma pasta para vigiar nas Definições, a aplicação procura aí novas faturas enquanto está aberta e verifica-as no seu computador.

## Dados de utilização anónimos (opcional, desativado por predefinição)

A aplicação pede-lhe autorização antes de enviar seja o que for. Se concordar, envia eventos anónimos, como "uma verificação terminou", "uma verificação falhou", "não foi possível abrir a pré-visualização", "um PDF foi aberto" (com o número de páginas), "uma ferramenta foi usada" (com o nome da ferramenta) ou "a aplicação falhou no ficheiro X, linha Y". Estes eventos ajudam-nos a encontrar e a corrigir problemas.

Cada evento pode incluir: o nome do evento, a versão da aplicação, a definição de idioma do Windows, um número de sessão aleatório que muda de cada vez que a aplicação é iniciada, e códigos curtos ou números, como a cor do resultado, o tipo de ficheiro (por exemplo, `pdf`), o número de ficheiros, se tem o Pro ou um código de erro.

Os eventos nunca incluem conteúdos de ficheiros, nomes de ficheiros, caminhos, nomes, montantes, nem números bancários ou fiscais. A aplicação remove qualquer valor que não pareça um código curto antes de o enviar.

Os eventos são enviados para a Aptabase ([aptabase.com](https://aptabase.com)), alojada na UE ou nos EUA. A Aptabase não utiliza cookies nem identificadores de dispositivo.

Pode desativar esta opção em qualquer altura, através do interruptor "Enviar dados de utilização anónimos" ("Send anonymous usage data"), no canto inferior esquerdo da aplicação.

## Atualizações

As atualizações provêm da Microsoft Store. A aplicação pode perguntar à Store se existe uma atualização. A declaração de privacidade da própria Microsoft abrange essa situação.

## Compras

As compras são efetuadas através da Microsoft Store. A aplicação pergunta à Store se tem o Pro e quantas verificações adicionais lhe restam. Nós não vemos os seus dados de pagamento.

## Comentários

O botão "Comentários" ("Feedback") abre a sua própria aplicação de e-mail com a sua mensagem, a sua classificação por estrelas, a versão da aplicação e o idioma da aplicação já preenchidos. Nada é enviado até premir Enviar na sua aplicação de e-mail. Não é anexada nenhuma fatura nem nenhum ficheiro. Utilizamos o seu e-mail apenas para lhe responder e para melhorar a aplicação.

Se os dados de utilização anónimos estiverem ativados, a aplicação regista também que foram dados comentários, apenas com a classificação por estrelas e o tema (por exemplo, "ideia"), nunca a sua mensagem.

A aplicação pode pedir-lhe uma classificação, no máximo duas vezes. As classificações e as avaliações são feitas através da Microsoft Store, ao abrigo dos termos da Microsoft. Se os dados de utilização anónimos estiverem ativados, a aplicação regista apenas se a caixa de classificação da Store foi usada ou fechada, nunca a sua classificação.

## Crianças

O PageSafe não foi concebido para crianças. Não recolhemos conscientemente dados de crianças.

## Alterações

Se esta política for alterada, a nova versão será publicada em https://github.com/longbyte-software/invoice-check-privacy, com uma nova data. A cópia dentro da aplicação muda com a atualização seguinte.

## Contacto

Dúvidas? Escreva para longle.152.work@gmail.com.
