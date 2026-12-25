# PageSafe PDF - Política de Privacidade

O PageSafe PDF ("PageSafe" na aplicação) chamava-se Invoice Check até à versão 1.0.1. É a mesma aplicação.

[English](README.md) · [Deutsch](de.md) · [Español](es.md) · [Français](fr.md) · [Italiano](it.md) · [Nederlands](nl.md) · [Polski](pl.md) · **Português** · [Tiếng Việt](vi.md) · [日本語](ja.md)

**Editor:** LongByte Software
**Última atualização:** 25 de dezembro de 2026
**Contacto:** longle.152.work@gmail.com

## Os seus ficheiros

O PageSafe abre e altera os seus PDFs, imagens e faturas no seu computador. Os ficheiros, o texto das páginas, as palavras-passe, os nomes dos ficheiros, os nomes das pastas, os nomes dos fornecedores, os montantes, os dados bancários e os números de IVA nunca são enviados para lado nenhum.

Alguns dados são guardados no seu computador, na pasta própria da aplicação (`%APPDATA%\com.invoicecheck.app`):

- os dados bancários que escolheu considerar de confiança, por fornecedor;
- os números e os totais das faturas que verificou, para detetar duplicados;
- quantos ficheiros verificou este mês (plano Gratuito);
- as suas definições;
- os caminhos dos últimos ficheiros abertos (mostrados como ficheiros recentes; pode limpar a lista);
- as assinaturas que criou (como imagens, para as poder usar de novo; pode remover cada uma na aplicação);
- as páginas que digitalizou e ainda não guardou como PDF, com a ordem, as rotações e os recortes, para que uma falha não as faça perder (na pasta `scans`). São eliminadas quando guarda o PDF ou elimina a digitalização;
- o último digitalizador e as últimas definições de digitalização que usou, e os digitalizadores que adicionou por endereço;
- cópias dos anexos de faturas de e-mails que verificou, para que possam ser apresentados. São eliminadas na próxima vez que a aplicação for iniciada.

Ao desinstalar a aplicação, esta pasta é removida.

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

## Dados de utilização anónimos (opcional, desativado por predefinição)

A aplicação pede-lhe autorização antes de enviar seja o que for. Se concordar, envia eventos anónimos, como "uma verificação terminou", "uma verificação falhou", "não foi possível abrir a pré-visualização", "um PDF foi aberto" (com o número de páginas), "uma ferramenta foi usada" (com o nome da ferramenta) ou "a aplicação falhou no ficheiro X, linha Y". Estes eventos ajudam-nos a encontrar e a corrigir problemas.

Cada evento pode incluir: o nome do evento, a versão da aplicação, a definição de idioma do Windows, um número de sessão aleatório que muda de cada vez que a aplicação é iniciada, e códigos curtos, como a cor do resultado, o tipo de ficheiro (por exemplo, `pdf`) ou um código de erro.

Os eventos nunca incluem conteúdos de ficheiros, nomes de ficheiros, caminhos, nomes, montantes, nem números bancários ou fiscais. A aplicação remove qualquer valor que não pareça um código curto antes de o enviar.

Os eventos são enviados para a Aptabase ([aptabase.com](https://aptabase.com)), alojada na UE ou nos EUA. A Aptabase não utiliza cookies nem identificadores de dispositivo.

Pode desativar esta opção em qualquer altura, através do interruptor "Enviar dados de utilização anónimos" ("Send anonymous usage data"), no canto inferior esquerdo da aplicação.

## Atualizações

As atualizações provêm da Microsoft Store. A aplicação pode perguntar à Store se existe uma atualização. A declaração de privacidade da própria Microsoft abrange essa situação.

## Compras

As compras são efetuadas através da Microsoft Store. Nós não vemos os seus dados de pagamento.

## Comentários

O botão "Comentários" ("Feedback") abre a sua própria aplicação de e-mail com a sua mensagem, a sua classificação por estrelas, a versão da aplicação e o idioma da aplicação já preenchidos. Nada é enviado até premir Enviar na sua aplicação de e-mail. Não é anexada nenhuma fatura nem nenhum ficheiro. Utilizamos o seu e-mail apenas para lhe responder e para melhorar a aplicação.

Se os dados de utilização anónimos estiverem ativados, a aplicação regista também que foram dados comentários, apenas com a classificação por estrelas e o tema (por exemplo, "ideia"), nunca a sua mensagem.

As classificações e as avaliações são feitas através da Microsoft Store, ao abrigo dos termos da Microsoft.

## Crianças

O PageSafe não foi concebido para crianças. Não recolhemos conscientemente dados de crianças.

## Alterações

Se esta política for alterada, a nova versão será publicada neste endereço, com uma nova data.

## Contacto

Dúvidas? Escreva para longle.152.work@gmail.com.
