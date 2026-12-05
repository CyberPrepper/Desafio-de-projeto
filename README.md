                       Engenharia de Malware (Ransomware & Keylogger)
- Autor: CyberPrepper — entusiasta de tecnologia e cibersegurança, amigo de pombos e paranoico por natureza.

- Apresentação
Nesta disciplina, iremos explorar conceitos de malware, com foco em ransomware e keylogger, entendendo seu funcionamento interno e como defendê-nos contra eles. ⁠

- Conhecimento prévio exigido
Fundamentos de Linux e sistemas operacionais
Máquinas virtuais (VirtualBox, VMware)
Terminal / Bash
Python para iniciantes
- Sobre mim
Entusiasta em tempo integral de sistemas operacionais, OSINT e cibersegurança. A privacidade é um direito fundamental para uma sociedade aberta na era eletrônica — distinta do segredo, pois representa o poder de se revelar seletivamente ao mundo.

                                      Tipos de Malware
- Tipo	: O que faz	

                                     Exemplos clássicos
- Vírus	Infecta arquivos/programas e se replica ao serem executados, corrompendo dados	(CIH, Stuxnet)
- Worm	Autorreplicante; espalha-se por redes sem ação do usuário, sobrecarregando sistemas	( ILOVEYOU, Conficker)
- Cavalo de Troia (Trojan)	Disfarça-se de software legítimo para obter acesso não autorizado	(Emotet, DarkComet)
- Ransomware	Criptografa ou bloqueia dados e exige pagamento (resgate) para restaurar o acesso	(WannaCry, LockBit)
- Spyware	Monitora secretamente a atividade do usuário e coleta dados sensíveis	(Pegasus, Superfish)
- Adware	Exibe anúncios indesejados e pode rastrear comportamento de navegação	—
- Rootkit	Concede controle de administrador ao atacante e se oculta profundamente no sistema	(ZeroAccess, Sony BMG)
- Keylogger	Registra todas as teclas digitadas para roubar credenciais e senhas	—
- Fileless (sem arquivo)	Executa-se na memória usando ferramentas nativas do SO (PowerShell, WMI), sem deixar rastros em disco	(Cobalt Strike)
- Botnet / Bots	Rede de dispositivos infectados controlados remotamente para DDoS, spam, etc.	(Mirai)
- Cryptojacker	Usa a capacidade de processamento da vítima para minerar criptomoedas sem consentimento	(CoinHive)
- Wiper (Wiperware)	Destrói dados permanentemente, sem possibilidade de recuperação	wiper da guerra (Rússia-Ucrânia)
- Backdoor	Cria uma porta de entrada oculta para acesso remoto persistente	(DoublePulsar, NetBus)
- Malvertising	Distribui malware através de anúncios maliciosos na web	—
- Bomba lógica (Logic bomb)	Ativa dano em condições predefinidas (data, evento, etc.)	—
- Scareware	Simula alertas de segurança falsos para extorquer a vítima	—
- Rogue Security Software	Falsos antivírus que "detectam" ameaças inexistentes para cobrar pela "remoção"	—
- Malware mobile	Projetado especificamente para infectar dispositivos móveis (apps maliciosos, smishing)	—
- Browser Hijacker	Altera o comportamento do navegador (busca, redirecionamentos) sem permissão	—
- Exploit	Aproveita vulnerabilidades de software para ganhar acesso não autorizado	—
- Dropper	Entrega e instala outros malwares no sistema	—
- Phishing / Engenharia social	Manipula o usuário para revelar credenciais ou baixar malware	—
- RAM Scraper	Captura dados temporariamente armazenados na memória (ex.: dados de cartões em PDVs)	—
- Air-gap malware	Infecta sistemas isolados da internet, geralmente via mídia física	(Stuxnet)

- Dado 2025 (ANY.RUN): Os tipos mais detectados globalmente são Stealer (155 mil), RAT (72 mil), Loader (69 mil) e Ransomware (42 mil). ⁠ No Brasil (ESET, Q1 2025), os trojans bancários lideram as detecções. ⁠

                                  Por que isso importa?
Todos os malwares se aproveitam de brechas — seja no sistema, seja na distração do usuário. Entender isso é o primeiro passo para nós, profissionais de cibersegurança, sabermos como nos defender e também defender nossas empresas e clientes desse tipo de problema.

Como o malware entra nos computadores e servidores das vítimas
1. Engenharia Social
Usa psicologia para fazer usuários leigos tomarem ações pré-determinadas pelos atacantes.

Vetores comuns:

 - Clicar em links maliciosos (e-mail, redes sociais, mensagens)
Instalar jogos ou softwares falsos
Abrir anexos falsos por e-mail
Disfarce de scripts maliciosos dentro de arquivos aparentemente inofensivos (ex.: PDF com macro, documento com exploit)
Tendência atual: os e-mails de phishing estão cada vez mais perfeitos — com logos, design profissional e português impecável. A urgência ("sua conta foi bloqueada") é o gatilho psicológico mais usado.

2. Exploração de Vulnerabilidades (Exploits)
Vulnerabilidades não corrigidas em software (browser, SO, plugins)
Ataques drive-by: basta visitar uma página comprometida
Ransomware como serviço (RaaS) explora exploits em servidores expostos na internet
3. Acesso por Credenciais Comprometidas
Senhas vazadas em breaches ⁠
Reuso de senhas
Falta de MFA (autenticação multifator)
4. Mídia Física / Acesso Local
Pen drives infectados (worm USB)
Acesso físico a máquinas em ambientes corporativos
Prática: como desenvolver um exemplo desse software
Agora que já conhecemos os tipos de malware e como eles entram nos sistemas, vamos simular o funcionamento de um ransomware e um keylogger em Python, em ambiente controlado.

- ⚠️ Aviso: Todo o exercício deve ser realizado em uma máquina virtual isolada (sem rede, com snapshot para restauração). O objetivo é entender o funcionamento para saber como se defender.

                                     O que vamos construir:

- Malware	O que simula	Bibliotecas
Ransomware	Criptografa arquivos, renomeia com extensão .locked, gera nota de resgate	cryptography (Fernet)
Keylogger	Intercepta teclas via hook do SO, grava em log, simula exfiltração via SMTP	pynput, smtplib

Fluxo do ransomware:

- Varredura de arquivos (os.walk) ⁠
- Geração de chave Fernet (AES-128 + HMAC)
- Criptografia e renomeação (.locked)
- Remoção do original
- Criação da nota de resgate

Fluxo do keylogger:

- Hook de teclado (listener on_press) ⁠
- Normalização de caracteres especiais ⁠
- Escrita em arquivo local (keylog.txt) ⁠
- Exfiltração simulada (SMTP / HTTP) ⁠
- Indicadores de detecção (o que o EDR/SIEM procura):

                                   Ameaça	Indicadores comuns
- Ransomware	Pico de I/O em disco; renomeação em massa; extensões incomuns; apagar Shadow Copies (vssadmin delete shadows); tráfego para C2/Tor
- Keylogger	Processo sem janela consumindo CPU; hooks de teclado não associados a software conhecido; conexões periódicas pequenas para destinos desconhecidos

                                      Defesa resumida:

- Ransomware: backup 3-2-1 offline + patching + menor privilégio + EDR ⁠
- Keylogger: EDR + auditoria de processos + MFA (senha vazada não basta) + conscientização anti-phishing ⁠
- Próxima aula: implementação passo a passo do ransomware em Python.

                                  Objetivos do módulo
- Quais são os principais tipos de malware ⁠
- O que são e como eles afetam os computadores das vítimas
- Como implementar na prática com scripts em Python ⁠
- Como resolver e como a nossa empresa, os computadores e os clientes podem se proteger desse tipo de golpe
- Nota: Também vamos discutir ao longo do curso como se defender desse tipo de problema.
-  A sequência de código a seguir será implementada em ambiente controlado (máquina virtual isolada) para que possamos entender o funcionamento em nível baixo.

                                     O que é malware?
- Definição: O termo vem da junção de malicious (malicioso) + software, em inglês. Em português, é qualquer programa ou código criado com intenção prejudicial. ⁠
- Diferença de um bug: Diferente de um erro de programação ou qualquer outro defeito, o malware é criado com intenção proposital — seu objetivo é causar dano, roubar informações, espionar alguém ou comprometer o funcionamento de um sistema ou rede de computadores.
- Exemplo prático: Imagine que você baixa um aplicativo ou jogo no fim de semana para relaxar. Na verdade, o software é disfarçadamente malicioso: em segundo plano, ele grava tudo o que você digita, copiando seus dados — inclusive mensagens enviadas pelo WhatsApp.
- Outro exemplo (phishing): Recebemos um e-mail dizendo que nossa conta bancária foi bloqueada. Esse é um golpe antigo, mas a diferença é clara:
Antigamente: e-mails mal formatados, com português cheio de erros.
Hoje: e-mails perfeitamente formatados, com logo bonitinha, design profissional e português impecável.
A mensagem afirma que a conta foi bloqueada e pede para clicar em um link para "desbloquear".
Por que as pessoas caem? Claro que a maioria das pessoas — sejam leigas ou não —, na hora do susto, acaba clicando no link. Ao clicar, um programa é instalado silenciosamente e passa a monitorar todas as ações no computador.
- Persistência: É importante destacar que o malware pode se apresentar de várias formas e a vítima nem sempre percebe imediatamente o que está acontecendo. Ele pode ficar oculto no sistema por dias, semanas ou até meses, colhendo informações, abrindo brechas e se espalhando para outros dispositivos.
- Exemplo de campanha recorrente: Todo ano, hackers fazem campanhas usando o nome da Receita Federal, enviando e-mails com o CPF da vítima (informação pública) dizendo: "Seu CPF está irregular, clique aqui para regularizar."



            Como implementar na prática com Python (ambiente controlado)
- ⚠️ Aviso: Todo o código a seguir deve ser executado exclusivamente em uma máquina virtual isolada, sem rede e com snapshot para restauração.

1. Ransomware simulado

- Bibliotecas: cryptography (classe Fernet — AES simétrico autenticado) 

                                           Fluxo:
- Gera uma chave criptográfica com Fernet.generate_key() e salva em chave.key ⁠
- Percorre a pasta test_files/ em busca de arquivos ⁠
- Criptografa o conteúdo de cada arquivo e salva com extensão .locked ⁠
- Remove o arquivo original ⁠
- Cria uma mensagem de resgate (LEIA-ME.txt) ⁠
- Restauração: O script decrypt.py lê a chave e reverte o processo, restaurando os arquivos originais. ⁠

                              2. Keylogger simulado

- Bibliotecas: pynput (intercepta eventos de teclado via hooks do SO) ⁠

                                          Fluxo:
- Registra cada tecla pressionada (on_press) ⁠
- Trata teclas especiais (Enter, Espaço, Backspace, Esc) ⁠
- Grava em log.txt (versão local) ⁠
- (Opcional) Envia o log periodicamente via smtplib sobre TLS (porta 587) para simular exfiltração de dados ⁠
- Dica: A extensão .pyw evita a abertura de um console visível, tornando a captura mais discreta.
 ⁠
                             
                              3. Estrutura mínima do projeto

![alt text](<fluxo mágico-1.jpg>)



                     Como se proteger: empresa, computadores e clientes
- Backup regular e offline — a defesa mais eficaz contra ransomware
- Atualizações de segurança (patches) em todos os sistemas
- MFA (autenticação multifator) em todos os acessos
- Treinamento de conscientização — ensinar a equipe a identificar e-mails de phishing
- Princípio do menor privilégio — usuários com acesso apenas ao necessário
- Segmentação de rede — limitar a propagação em caso de infecção
- Antimalware/EDR com detecção comportamental (não apenas por assinatura)
- Política de e-mail seguro — verificar remetentes, desconfiar de urgência e links
- Restrição de executáveis — bloquear scripts e programas não autorizados
- Monitoramento e resposta a incidentes (SOC/SIEM) — detectar anomalias em tempo real
               
                                          Resumo
- Malware são "vírus digitais" que entram sem que a gente perceba, se escondendo. Quando a gente vê, eles já causaram prejuízo. Dependendo do tipo, esse prejuízo pode ser grave: roubo de dados bancários, perda total de arquivos ou até bloqueio completo do sistema — como vemos em ataques a empresas, escolas e até hospitais.


                             Ambiente de desenvolvimento

- Pré-requisito: Um editor de código capaz de executar scripts em Python.
- Opções comuns:
- Neovim
- VS Code
- Zed
- Escolha do curso: VS Code.
- Por que VS Code? É gratuito, multiplataforma, possui extensões para Python (interpretação, linting, depuração) e é amplamente usado na indústria.

                             Objetivo da prática
- Entender na prática como funciona um ransomware.
- Basicamente, um ransomware criptografa os arquivos da vítima, bloqueia o acesso e exige um resgate para devolver os dados.
- O que vamos fazer é simular o comportamento do ransomware de forma totalmente segura, dentro de um ambiente controlado.
- Isso vai nos ajudar a ver o funcionamento real dessa ameaça e como a gente consegue evitá-la.
- ⚠️ Aviso: Todo o exercício deve ser realizado em uma máquina virtual isolada (sem rede, com snapshot). Nunca execute em um computador real com dados importantes.

                               Cenário do ataque (simulação)
- Digamos que, numa hipótese (não é verdade!), vocês são os atacantes e querem que o computador da vítima perca o acesso aos seus arquivos. O que precisamos fazer?

- Encontrar os arquivos da vítima.
- Criptografar esses arquivos com uma chave que só "nós" temos.
- O usuário não vai conseguir abrir mais nada — tudo fica embaralhado e inacessível.
- Deixar uma mensagem de resgate (imagem ou texto) informando que é preciso pagar para recuperar os arquivos.
- Esse é o funcionamento básico de um ransomware. Exatamente isso que vamos construir agora.

                    Passo a passo: montando o ambiente

![alt text](<fluxo mágico2 -1.jpg>)


                          2. Criar os arquivos de teste
- Arquivo 1 — senha.txt:

- Dio_magico@hackers!@#

- Arquivo 2 — dados_confidencias.txt:

- 1 kshsuhauhauhsuh
- 2 hsushuheuhuhudjjdhjeh
- 3 ushsuhsuhsuhckdhuhdudhduh

Esses arquivos representam os dados da vítima. Use apenas informações fictícias — nada que seja realmente sensível.

                           3. Escrever o script do ransomware
- Com os arquivos de teste prontos, o próximo passo é escrever o script que vai simular o ransomware.

Lógica do script:

- Localizar os arquivos da vítima — percorrer a pasta test_files/ e coletar todos os arquivos, exceto a chave criptográfica e o próprio script.
- Gerar uma chave criptográfica (Fernet — AES-128 + HMAC).
- Criptografar o conteúdo de cada arquivo e salvar com extensão .locked.
- Remover o arquivo original.
- Criar a mensagem de resgate (LEIA-ME.txt).
- Vamos implementar o código completo e depois passar função por função para entender o que está sendo feito.

                          4. Início do código (ransomware.py)
- from cryptography.fernet import Fernet
- import os

- Fernet — classe de criptografia simétrica autenticada (AES-128-CBC + HMAC-SHA256) da biblioteca cryptography.
- os — módulo para interagir com o sistema de arquivos (listar pastas, renomear, apagar).
- Revisão do que fizemos até aqui
- Criamos 2 arquivos que representam os dados da vítima: um de senhas e outro de dados confidenciais.
- Criamos a pasta malware_python com a estrutura de pastas.
-Iniciamos o script ransomware.py importando as bibliotecas necessárias.
- Próximo passo (próxima aula): implementar a função de geração da chave e o loop de criptografia dos arquivos.



![alt text](<1 - criando - ransomware-1.jpg>)


![alt text](<2 - criando - ransomware-1.jpg>)

Explicação do código
Objetivo geral: Criptografar todos os arquivos de um diretório usando Fernet (AES-128 em modo CTR + HMAC) e deixar uma mensagem de resgate.

                                  
                                          1. Importações
Fernet — classe de criptografia simétrica (chave única para cifrar e decifrar)
os — para navegar no sistema de arquivos

- Observação pessoal (baseada na aula):

- O código chama a biblioteca de criptografia da classe Fernet, que cuida da parte de criptografar e descriptografar os dados.
- O módulo import os serve para navegar pelas pastas do sistema e encontrar os arquivos do alvo.


                                       2. gerar_chave()

Gera uma chave aleatória de 32 bytes (base64)
Salva em chave.key em modo binário ("wb")

- Observação pessoal (baseada na aula):

- Aqui começa a função que vai gerar uma chave criptográfica.
- A chave é única e vai permitir transformar dados originais em dados criptografados.
- Também chama a função para descriptografar, caso se tenha posse da chave de criptografia.
- A chave é salva num arquivo chamado chave.key. Esse arquivo é muito importante: sem ele, a vítima não irá conseguir recuperar os dados.

                             3. carregar_chave()

Lê o arquivo chave.key em modo binário ("rb")
Retorna a chave como bytes para reutilização

- Observação pessoal (baseada na aula):

- Essa função carrega a nossa chave; é uma função que lê a chave do arquivo.
- Isso é necessário para podermos usar a chave mais tarde, para completar o processo de criptografia.

                        4. criptografar_arquivo(arquivo, chave)

Cria uma instância Fernet(chave)
Lê o arquivo inteiro em memória ("rb")
Criptografa os dados com f.encrypt(dados)
Sobrescreve o arquivo original com o conteúdo criptografado ("wb")
⚠️ Não salva cópia do original — a decifração só é possível com a chave


Observação pessoal (baseada na aula):

- Essa é a parte mais importante do código.
- Aqui temos a função de criptografia num único arquivo: vamos abrir o arquivo original, ler os dados, criptografar esses dados com a chave, sobrescrevendo o conteúdo do arquivo com os dados criptografados.
- Após isso, se alguém tentar ler o arquivo, vai ver um monte de caracteres sem sentido.
- Ou seja, é aqui que entramos pedindo resgate.

                     5. encontrar_arquivos(diretorio)

Usa os.walk() para percorrer o diretório recursivamente
Para cada arquivo, monta o caminho completo com os.path.join()
Filtra (exclui): o próprio script (ransoware.py) e qualquer arquivo .key
Retorna a lista de caminhos a criptografar

- Observação pessoal (baseada na aula):

- Aqui nós temos uma função que vai procurar os arquivos dentro da pasta da vítima.
- Essa função vai percorrer todas as subpastas e vai identificar os arquivos, criando uma lista com os caminhos.
- Repare que colocamos aqui uma condição para não criptografar o próprio script e nem a chave; caso contrário, poderíamos perder o controle.
- Isso mostra como o atacante pensa: precisando proteger o próprio malware.


                                  6. criar_mensagem_resgate()

Cria o arquivo LEIA ISSO.txt com texto de resgate

- Observação pessoal (baseada na aula):

- Por fim, nós temos a função de resgate, onde a gente cria uma mensagem de resgate.
- Essa é a parte mais voltada à psicologia do ransomware.
- Basicamente, o meliante deixa instruções para a vítima, explicando o que aconteceu, quanto dinheiro deve ser pago, para onde deve enviar o dinheiro, etc.
- Mesmo sendo texto simples, esse tipo de mensagem causa desespero em quem perde acesso aos arquivos. Imagine se forem arquivos de suma importância para a vítima.

                               7. main() — fluxo de execução

Passo	Ação
1	Gera e salva a chave
2	Carrega a chave de volta (simula "esquecer")
3	Lista os arquivos do diretório test_files
4	Loop: criptografa cada arquivo um a um
5	Cria a mensagem de resgate
6	Imprime confirmação

- Observação pessoal (baseada na aula):

- Aqui temos a função principal, executando tudo em sequência: gera chave, carrega chave, encontra os arquivos, criptografa todos os arquivos e cria a mensagem de resgate.
- No final, ainda temos uma mensagem impressa no terminal para confirmar que tudo foi feito com sucesso.
- A linha final serve para garantir que, se o script for executado diretamente, a função main vai ser chamada.

                             8. if __name__ == "__main__"

Garante que main() só roda quando o script é executado diretamente (não quando é importado como módulo)
Lógica central
Gerar chave → Criptografar arquivos in-place → Deixar rastro (mensagem) → A única forma de recuperar é ter a chave salva.

Ponto fraco do design: a chave fica no mesmo diretório (chave.key), o que torna a "criptografia" reversível para quem tiver acesso ao disco — em um cenário real de ransomware, a chave seria enviada remotamente para o atacante.


Executando script :
- Abra o terminal no vs code
- Digite o comando: python3 ./ransomware.py  (ou qualquer nome que você tenha dado ao arquivo.)

![alt text](<3 - criando - ransomware-1.jpg>)

- Os dados na pasta criada devem aparecer criptografados.

                             Lendo aviso de regaste




![alt text](<4 - criando - ransomware-1.jpg>)

- Arquivos de senhas .txt, todos foram criptografados com ransomware escrito em  python.
- A chave de descriptografia foi salva no arquivo chave.key , dentro destro do mesmo diretórios,mas em um ataque real a chave seria enviada para um servidor remoto c2 , comando e controle.

O que é um servidor c2?

Um servidor C2 (Command and Control / C&C) é a infraestrutura controlada por um atacante que atua como hub central de comunicação com dispositivos comprometidos. ⁠ Após o malware infectar um sistema, ele "liga para casa" (phones home) estabelecendo um canal oculto com o servidor C2, por meio do qual o atacante:

Emite comandos remotos (executar processos, roubar credenciais, mover-se lateralmente)
Recebe dados exfiltrados (arquivos, senhas, screenshots)
Entrega payloads adicionais (novos malwares, ferramentas)
Mantém persistência no sistema vítima ⁠
O canal de comunicação geralmente se disfarça como tráfego legítimo usando HTTP/HTTPS (portas 80/443), DNS tunneling (porta 53) ou até serviços em nuvem como Office 365 e Telegram. ⁠ O malware faz beaconing — consultas periódicas em intervalos regulares ou aleatórios — para receber novas instruções sem chamar atenção. ⁠


Consdierações sobre ransoware

- Após a perca do acesso a vítima, teria apenas um caminho para recuperar os arquivos, ter acesso a chave de descriptográfia.
- Um ransoware funcional pode agir em poucos segundo, causando severos prejuizos.
- O que foi ensinado nesse nesse repositório, é apenas simular esse comportamente em ambiente controlado.
- Todo conhecimento contido nesse documento é para fins educacionais.
- Nunca rode este tipo de script fora de um ambiente controlado.
- Entender como um ataque funciona é o primeiro passo para saber se defender.

                Criando e executando código de descriptografia em Python

- Nesse passo iremos de descriptografar os arquivos usando a chave correta.
- que é o que atacante oferecia depois do pagamento do resgate, na prática muitos pagam e se quer vão receber a chaves do regaste.

- crie um nove arquivo dentro da pasta test_files chamado descriptografar.py
- O papel desse script vai ser o oposto do ransomware.
- Esse script vai pegar arquivos criptografados, aplicar a chave e reverter os dados ao formato original.
- Se a chave estiver correta, os arquivos voltam ao normal
- Se a chave não for a correta os arquivos vão continuar inacessiveis.

sugestão de melhoria de código


- Correção no ransomware.py
- Para que rodar o script mais de uma vez não perca a chave, modifique gerar_chave():

![alt text](<fluxo mágico3 -1.jpg>)

Agora a chave só é criada se não existir — rodar o ransomware novamente reutiliza a mesma chave.

![alt text](<6 - criando - ransomware-1.jpg>)


                                       Conferindo resultado


![alt text](<7 - criando - ransomware-1.jpg>)

Projeto de ransomware concluido.

Agovamos vamos para o projeto keylogger.


    - Keylogger é um tipo de malware que tem como objetivo regristrar tudo que é digitado no teclado da vítima.
- Cada letra que é pressionada , seja uma letra, um número, um espaço, uma tecla especial etc.

- Após infecção por este tipo de malware, tudo que vocẽ digital é gravado em um arquivo.

Isso pode incluir:

- Senhas
- Conversas
- Dados bancários
- Projetos 

Entre outras coisas! 



Essa clase de  malware  possui um  dos ataque mais silenciosos e possui amplo registros de ataques.

- Nesse documento iremos criar um keylogger simples, em formato educacional para conseguirmos entender como essa classe  malware funciona e como é posssivel se proteger.


- Iremos fazer isso em um ambiente seguro com dados de teste e dentro de um cenário simulado.

- objetivo aqui é meramente mostrar como e fácil capturar tudo que é digitado em um teclado de computador , e como isso pode ser perigoso se for parar em maõs erradas.



Para esse experimento iremos usar uma biblioteca chamada Pynput.


- A pynput é uma biblioteca do Python, disponível no PyPI, projetada para controlar e monitorar dispositivos de entrada, especificamente o mouse e o teclado. ⁠ Ela permite que desenvolvedores criem scripts de automação para simular digitação, movimentos de cursor, cliques e rolagem, além de detectar eventos de entrada em tempo real, como pressionamentos de teclas e ações do mouse. ⁠

A biblioteca é multiplataforma, funcionando em Windows, macOS e Linux, e é estruturada em dois módulos principais:

pynput.mouse: Contém classes para controlar e monitorar o mouse ou trackpad. ⁠
pynput.keyboard: Contém classes para controlar e monitorar o teclado.



- Para utilizá-la, é necessário instalá-la via terminal com o comando:

- Debian / Ubuntu	sudo apt install python3-pynput (ou pip install pynput)
- Microsoft Windows	py -m pip install pynput (ou pip install pynput)
- Fedora / RHEL / Rocky	sudo dnf install python3-pynput (ou pip install pynput)
- Arch / Manjaro	yay -S python-pynput (AUR) ou pip install pynput

   

Uma vez instalada, os módulos são importados do pacote principal, como em: from pynput import mouse, keyboard. ⁠ Ela é amplamente utilizada para automação de tarefas repetitivas, criação de macros, testes de software e utilitários de acessibilidade. ⁠



lógica de aplicação

- 1-  Vai ficar em execução em segundo plano?
- 2-  Toda vez que o usuário digitar uma tecla, o programa vai essa tecla
- 3-  O que for digitado, será gravado em um arquivo .txt
- 4- O arquivo vai mostrar tudo o que foi digitado, de forma sequencial.

O keylloger vai ficar em execução em segundo plano capturando teclas digitadas em nosso teclado, tudo que for capturado sera salvo em arquivo de texto  e por fim tudo que foi digital sera salvo em forma sequêncial, obtendo  histórico completo do que foi digitado.

- Veremos claramente como um código python é capaz de capturar informaçẽos sensiveis, sem que a vítima perceba.

   
                                Criando nosso keylogger:




![alt text](<1 - keylogger-1.jpg>)


                                     Lógica do Código

1. Importação e Constantes

- from pynput import keyboard

- Importa a biblioteca pynput, que captura eventos de teclado em nível de sistema (funciona em Windows, Linux e macOS).

- IGNORAR = { keyboard.Key.shift, keyboard.Key.shift_l, ... }

- Um conjunto (set) de teclas que devem ser ignoradas. Usa set porque a verificação key in IGNORAR é O(1) — muito mais rápido que uma lista.

Observação sobre a aula:

Essa biblioteca vai permitir que a gente monitore o teclado em tempo real, toda vez que a tecla for pressionada. Depois, chamamos o conjunto IGNORAR e listamos algumas teclas que não queremos gravar em nosso log: shift, ctrl, alt, caps lock, etc. Teclas que não possuem um valor direto e são usadas em combinações com outras teclas. Se essas teclas fossem registradas, deixariam o log muito poluído; consequentemente, não vale a pena. Por isso, decidimos ignorar essas teclas.

2. Função on_press(key)

É o callback — a função que o listener chama automaticamente a cada tecla pressionada; ela vai chamar automaticamente uma função no nosso código.

![alt text](<2 - keylogger-1.jpg>)
 
                                      Lógica central:

- key.char só existe em teclas que produzem um caractere visível (letras, números, símbolos). Se a tecla for "especial" (Enter, Esc, F1...), o atributo não existe → AttributeError → cai no except.
No except, uma cascata de if/elif mapeia cada tecla especial para a string que quer registrar.
IGNORAR serve para descartar modificadores (Ctrl, Alt, Shift) que não geram texto útil.

Observações sobre a aula:

- Nós temos a função principal do nosso keylogger, chamada on_press. 
- Essa função é chamada automaticamente toda vez que uma tecla for pressionada, e dentro dela utilizamos um try para tentar capturar o caractere da tecla digitada.
-  Se for uma tecla normal, como uma letra ou número, o .char vai funcionar e escrever esse caractere em um arquivo chamado log.txt.
-  Mas nem todas as teclas possuem um char; por exemplo, as teclas Enter, espaço e Backspace. Elas não são consideradas caracteres; consequentemente, se tentarmos capturar essas teclas como caractere, o Python vai lançar uma exceção.
-  É por isso que estamos usando except para tratar esses casos. Dentro do except, nós estamos verificando se a tecla é Enter, Tab, Backspace ou Esc. 
- A gente trata cada tecla de uma forma: o espaço é registrado como espaço mesmo, o Enter é convertido com \n para quebrar a linha, o Tab vira barra t, como nos editores de texto. O Backspace, colocamos um espaço também, e o Esc foi marcado como [ESC].

3. Escrita em Arquivo


- with open("log.txt", "a", encoding="utf-8") as f:

- Parâmetro	Significado
"a"	Append — não apaga o que já existe, só acrescenta
encoding="utf-8"	Suporta acentos (ç, ã, é...)

- O with garante que o arquivo é fechado automaticamente após cada escrita, mesmo se houver erro.

⚠️ Abrir/fechar o arquivo a cada tecla é ineficiente. Para uso real, abriria uma vez e usaria f.flush().

4. Listener (Laço Principal)


- with keyboard.Listener(on_press=on_press) as listener:
    listener.join()

- keyboard.Listener(...) cria um objeto que registra o callback on_press.
with inicia o listener ao entrar no bloco e o encerra ao sair (Ctrl+C).
listener.join() bloqueia a thread atual, mantendo o programa vivo e "escutando" indefinidamente. Sem ele, o script terminaria instantaneamente.

                               5. Fluxo Completo (Resumo)

![alt text](<3 - keylogger-1.jpg>)
    


                             Observações sobre a aula:

- E, por fim, estamos finalizando o nosso código. Por quê? Porque precisamos ter a função para capturar (escutar) o nosso teclado. Uma coisa importante a se dizer: se a tecla estiver na lista de teclas que nós queremos ignorar, como Ctrl, Shift, etc., simplesmente a gente não vai gravar nada. E, se for uma tecla diferente ou desconhecida, iremos gravar o nome da tecla entre colchetes. Exemplo: [F1] ou [media_volume_up]. A parte final do nosso código é a que inicia o nosso listener, a nossa escuta, ou seja, o ouvido do teclado, que irá rodando no fundo e chamando a função on_press a cada tecla pressionada. E, por fim, a linha final listener.join() serve para manter o script rodando até que ele seja interrompido manualmente.

- Observação de Segurança
Este código é um keylogger. Usá-lo em máquinas que não são suas ou sem consentimento explícito do dono é crime (art. 154-A do Código Penal Brasileiro — invasão de dispositivo informático). O uso legítimo é em máquinas próprias para automação, testes ou estudos.



 Objetivo: Executar um keylogger em Python para compreender, de forma defensiva, como esse tipo de ataque funciona.

Pré-requisitos
- Abrir o terminal no VS Code para executar o keylogger escrito em Python.
- Garantir que a biblioteca pynput esteja instalada na máquina:

pip3 install pynput

- pynput é uma biblioteca Python para controlar e monitorar o teclado e o mouse. Funciona em Windows, macOS e Linux.
- pynput.keyboard — simular teclas (press, type) e escutar eventos do teclado (Listener).
- pynput.mouse — mover o cursor, clicar, rolar e escutar eventos do mouse.
- No Linux, requer X11 (não funciona em Wayland sem configuração extra).


Execução

- Sistema operacional: Linux (base Ubuntu/Debian).
- Comando no terminal:

- python3 ./keylogger.py

- Abra um novo documento de texto na aba Explorer do VS Code, escreva algo e depois confira o arquivo criado pelo script: log.txt.
- Se tudo estiver correto, as informações digitadas serão capturadas no arquivo log.txt.
- Teste expandido
- Após o teste no editor, repita o processo digitando no navegador, em chatbots, mensageiros e e-mail.
- Confira se os dados foram capturados no log.txt.


Reflexão

- Agora imagine que esse mesmo código rode disfarçado ou envie os dados para um e-mail em vez de salvá-los em um arquivo local.
- O usuário nem saberia que está sendo monitorado.
- Essa prática revela um ponto importante: uma ameaça não precisa ser complexa para ser perigosa.
- Um keylogger, mesmo simples, pode causar grandes problemas se cair em mãos erradas.
- Por isso, a segurança da informação começa com o nosso conhecimento sobre como esses ataques são efetuados.

                 Teste: Escrevendo informações em um broco de notas.

![alt text](<4 - keylogger-1.jpg>)

                                 Teste: Captura em tempo real.


![alt text](<5 - keylogger-1.jpg>)




O script está funcional, mas precisamos abrir um terminal em uma janela no Python.
- Isso facilita a detecção; qualquer pessoa que veja essa janela aberta vai suspeitar que existe algo estranho.
- Agora nosso plano é tornar o keylogger oculto no sistema. O keylogger vai continuar rodando e monitorando tudo, mas sem exigir nenhuma interface, nenhuma janela e nenhum aviso habitual.
- Esse comportamento é mais próximo de malware real, operando em completo silêncio.


- Métodos Comuns de Ocultação
- Embebição em Arquivos Legítimos: Técnicas como steganografia ou empacotamento SFX (Self-Extracting) são usadas para esconder o executável do keylogger dentro de arquivos comuns, como imagens (.jpg), - - PDFs ou instaladores legítimos. Quando o usuário abre o arquivo legítimo, o código malicioso é extraído e executado silenciosamente. ⁠
- Modo Invisível e Rootkit: Softwares dedicados oferecem um "modo invisível" que remove o ícone da barra de tarefas, oculta o processo no Gerenciador de Tarefas e impede que o programa apareça na lista de aplicativos instalados. ⁠ Alguns utilizam técnicas rootkit para se esconderem do sistema operacional e de antivírus baseados em arquivos. ⁠
- Persistência e Inicialização: Para manter a execução em segundo plano mesmo após reinicializações, o keylogger é frequentemente registrado em entradas de inicialização automática, chaves de registro ou tarefas agendadas do Windows. ⁠
- Criptografia e Ofuscação: Ferramentas como crypters (ex: Heaven Crypter, ConfuserEx) são utilizadas para ofuscar o código do keylogger, tornando-o "indetectável" por scanners de antivírus tradicionais que dependem de assinaturas.


1. Rodar em background (equivalente imediato)
nohup python3 /caminho/para/script.py > /dev/null 2>&1 &

- nohup — o processo sobrevive ao fechamento do terminal ⁠

 - use > /dev/null 2>&1 — descarta stdout e stderr ⁠
- & — executa em background ⁠
- Para parar: pkill -f script.py ⁠



- Ponto crítico de reflexão: se um simples script desse consegue capturar tudo sem ser percebido, imagine um malware mais elaborado, mais criptográfico etc.

- O que esse malware seria capaz de fazer?

- Imagine uma pessoa com expertise na área de cibersegurança, se não consultasse os logs e tivesse ferramentas antimalware varrendo o sistema operacional, firewall fazendo leitura ativa das portas.

- Não detectaria esse malware oculto; agora imagine uma pessoa leiga, o quão fácil seria evadir as defesas.

- Esse tipo de ataque furtivo é o padrão de dados reais, e muitas vezes é assim que, em ataques furtivos, dados reais são roubados sem que ninguém perceba.


                                Próximos passos
- A próxima etapa é mostrar o que acontece mais próximo dos ataques reais.

- Enviaremos os dados capturados remotamente ao atacante.
- Automatizaremos os envios dessas informações por e-mail.
- O invasor vai receber as informações a cada minuto, mesmo que não tenha mais acesso ao computador da vítima.

O malware ficará:

- Rodando em segundo plano
- Capturando todas as informações que o usuário digita
- Enviando e recebendo essas atualizações por e-mail
- Configuração prévia
- Antes de escrever o código, precisaremos configurar algumas coisas:

- Criar uma nova conta de e-mail no Gmail (especificamente para testes — não utilize seu e-mail pessoal).
- Ativar a verificação em duas etapas.
- O Google não permite login direto com a senha comum em aplicativos externos (como Python).
- Acessar myaccount.google.com/apppasswords e criar a senha do aplicativo para Python. Anote-a — vamos usá-la mais adiante, após escrever o script.



 Observação importante

- Em ataques reais, os atacantes não usam e-mail. Em vez disso, as informações são criptografadas e enviadas para um servidor remoto C2, controlado pelos atacantes.

- Ataques de Comando e Controle (C2)
- Os ataques de C2 operam através de uma comunicação remota e criptografada entre o malware instalado na vítima e um servidor controlado pelos atacantes, estabelecendo um canal seguro para envio de dados exfiltrados e recebimento de instruções.

- Canal de comunicação: o tráfego é frequentemente ofuscado (criptografado com AES, codificado ou misturado com protocolos legítimos como HTTP/HTTPS e DNS) para evitar detecção por ferramentas de segurança.
- Função do servidor C2: atua como uma central de operações que gerencia dispositivos infectados (bots), permitindo a coleta de credenciais, movimentação lateral na rede e execução de ransomware.
- Exemplo de técnica: em alguns golpes, o malware extrai módulos maliciosos, compacta as informações roubadas e as envia diretamente ao servidor dos invasores via requisições HTTP, sem utilizar e-mail como meio de transferência.



                                Escrevendo código:

⚠️ Email de origem, email de destino e senha EMAIL vão estar ocultos por questões de privacidade.
- ⚠️ Coloque essas informações entre  " "


![alt text](<6 - keylogger-1.jpg>)

Uma etapa extremamente comum em malware reais é a exportação dos dados para servidores remotos.
- Todo o procesos é feito de forma a chamar o mínimo de atenção.
- Faremos todo esse processo em  ambiente controlado, com conta de teste e com fins educacionais.
- Para isso usuaremos uma bibliotecas como smtplib OU SMTP protocol client e nosso email.
- O python já vem com esse biblioteca por padrão, conseguentemente na maioria dos sistemas não preciamos instalar nada,
- E caso não tenhamos esse biblioteca instala vamos rodar o comando pib install secure-smtplib para windows ou pip3 install secure-smtplib (Debian/ubuntu)


         Fazendo Troubleshooting no linux com chat bot focado em programação.

- Troubleshooting é o processo sistemático e lógico de identificação, diagnóstico e resolução de problemas em sistemas, equipamentos, softwares ou processos, com o objetivo de restaurar a funcionalidade normal no menor tempo possível. ⁠ Traduzido literalmente como "solução de problemas" ou "resolução de falhas", essa técnica é amplamente utilizada em Tecnologia da Informação (TI), engenharia e manutenção industrial. ⁠

O método não se limita a corrigir sintomas, mas busca a causa raiz da falha para evitar sua recorrência. ⁠ As etapas principais incluem:

Identificação: Coleta de informações sobre o problema e seus sintomas. ⁠
Diagnóstico: Análise lógica para isolar a origem da falha (hardware, software, rede, etc.). ⁠
Resolução: Implementação da correção e verificação de que o sistema voltou ao funcionamento adequado.

- O heredoc não está funcionando no seu terminal. Use python3 para reescrever o arquivo — é à prova de problemas de indentação:

Confirme:
- python3 -c "
open('./keylogger_email.py','w').write('''from pynput import keyboard

- cat -n ./keylogger_email.py 

- A linha do try: deve ter 8 espaços (alinhada com msg = MIMEText(log)). Depois:

- python3 ./keylogger_email.py  


- O que é erro de indentação
- No Python, a indentação (espaços no início da linha) define a estrutura do código. ⁠ Não é cosmética como em C ou Java — ela determina qual bloco de código pertence a qual if, for, def, etc.

- Quando você erra a indentação, o Python interpreta o código como se ele estivesse em um lugar diferente do que você pensou. ⁠ No seu caso:

- if log:                    # bloco A (4 espaços)
- msg = MIMEText(log)    # pertence ao if
- try:                       # ← 4 espaços → NÍVEL DO "def", NÃO do "if"
- server.send_message(msg)  # roda MESMO se log = ""

- O try estava no mesmo nível do if, não dentro dele. Então quando log estava vazio, msg nunca foi criado, e send_message(msg) quebrou com UnboundLocalError.


- Como eu cheguei ao diagnóstico
- O erro do Python já dizia: cannot access local variable 'msg' where it is not associated with a value. Isso significa que msg é uma variável local da função (o Python detectou a atribuição msg = MIMEText(log) em algum lugar), mas não teve valor atribuído no momento em que foi lida. ⁠
- Lendo o código, vi que msg só é criado dentro de if log:. Se log está vazio (o que acontece nos primeiros 60 segundos, antes de o usuário digitar), o if é pulado e msg não existe.
- Conclusão: o try que usa msg precisa estar dentro do if, para que só tente enviar quando msg realmente foi criado.
- Confirmei com o cat -n que você colou: a linha 19 (try:) tinha 4 espaços, igual ao if — ou seja, estava fora do bloco, não dentro.
- A regra geral: se uma variável só existe dentro de um if, qualquer código que a use precisa estar no mesmo nível de indentação (dentro) daquele if


- Esse erro vem do seu editor (VS Code, gedit, etc.), não do Python.

- O que aconteceu: você usou python3 -c "..." no terminal para sobrescrever o arquivo no disco. O editor ainda tinha a versão antiga em memória e detectou que o arquivo mudou por fora.

Como resolver:

- Clique em "Overwrite" (ou "Salvar de qualquer forma") no editor para substituir a versão em memória pela que está no disco.
Ou simplesmente feche o editor e reabra o arquivo — ele vai carregar a versão correta do disco.
Depois confirme com cat -n ./keylogger_email.py que o conteúdo está correto (linha 19 com try: indentado com 8 espaços).


                                    Lógica de programação

- Análise do Código: Keylogger com pynput
- ⚠️ NOTA DE ATENÇÃO: Esta análise tem exclusivamente fins educativos, dentro do contexto de um laboratório de cibersegurança. A execução de keyloggers em sistemas de terceiros sem autorização é crime (Art. 154-A, Código Penal).

         1. Imports e Dependências
- from pynput import keyboard
- from pynput import keyboard  # ← import duplicado (redundante)

- A biblioteca pynput é um pacote Python para capturar e simular eventos de teclado e mouse em nível de sistema.
- O import duplicado não causa erro, mas é ruído de código — o Python simplesmente ignora a segunda importação.
- Nota de design: Em um código de produção, isso seria corrigido com um único import.

        2. Estrutura de Dados: IGNORAR


![alt text](<7 - keylogger-1-1.jpg>)
- Aspecto	Análise
- Tipo	set (conjunto) — permite verificação de pertinência em O(1)
- Finalidade	Lista de teclas modificadoras que não produzem caractere visível e, portanto, não devem ser logadas.
- Decisão de design	Ignorar modificadores em vez de logá-los como [SHIFT] simplifica a saída do log, mas perde informação (ex.: Shift + A = A vs a — o código não diferencia).

- 💡 Crítica lógica: O set ignora modificadores, mas não captura a combinação. Um keylogger mais sofisticado registraria Shift+A como A (maiúscula) ou logaria o modificador para reconstruir a tecla exata.



![alt text](<8 - keylogger-1-1.jpg>)

- 3.1. Lógica de fluxo (try/except como "dispatch")
O código usa um padrão incomum e frágil: em vez de verificar o tipo da tecla com if/elif, ele lança e captura uma exceção para separar teclas "normais" das especiais.


![alt text](<9 - keylogger-1-1.jpg>)

⚠️ Crítica lógica: Usar try/except para controle de fluxo (em vez de if hasattr(key, 'char')) vai contra as boas práticas de programação. O padrão idiomático em Python seria:

![alt text](<10 - keylogger-1-1.jpg>)

- O backspace apaga o caractere anterior, mas o código grava um espaço no lugar. Isso significa:

- O log não reflete o estado real do texto digitado.
- Se o usuário digitou hello e depois apagou o o, o log mostra hell (com espaço) em vez de hell.
- Para fins forenses, isso é uma falha: o log não reconstrói fielmente o que foi digitado.

          3.3. Gerenciamento de arquivo
- with open("log.txt", "a", encoding="utf-8") as f:

- Aspecto	Análise
- Modo "a"	Append — abre, escreve no final, fecha. Cada tecla reabre o arquivo.
- with statement	Garante fechamento seguro do arquivo, mesmo em erro
- encoding="utf-8"	Suporte a acentos e caracteres especiais
- Performance	Abrir/fechar o arquivo a cada tecla é ineficiente. Em produção, o arquivo seria mantido aberto ou o buffer seria escrito em lotes
- Segurança	O arquivo é criado no diretório de trabalho atual — sem controle de permissões, qualquer processo com acesso ao diretório pode lê-lo

                  4. O Listener — Loop Principal
- with keyboard.Listener(on_press=on_press) as listener:
-   listener.join()

- Aspecto	Análise
- keyboard.Listener	Cria um listener global que captura todos os eventos de teclado no sistema
- on_press=on_press	Registra a callback para o evento de tecla pressionada (não captura tecla solta)
- listener.join()	Bloqueia a thread principal, mantendo o programa ativo indefinidamente
- with statement	Ao sair do bloco, o listener é encerrado limpa (mas como join() bloqueia, só sai por Ctrl+C ou kill)

⚠️ Nota de design: O código não captura on_release. Isso significa que:

- Teclas mantidas pressionadas (ex.: segurar A) não geram múltiplos eventos (depende do key repeat do SO).
- Não há forma de saber quando uma tecla foi solta — informação útil para detectar padrões de digitação.

![alt text](<11 - keylogger-1-1.jpg>)

- Complexidade: O código é linear, sem classes, sem threads explícitas (o pynput gerencia internamente). É um script monolítico de ~30 linhas efetivas.

                       6. Pontos Fortes e Fracos
- ✅ Simplicidade	Fácil de entender e ensinar
- ✅ with para I/O	Gerenciamento seguro de recursos
- ✅ set para IGNORAR	O(1) na verificação
- ❌ try/except como dispatch	Anti-pattern; deveria ser if/else
- ❌ backspace → espaço	Log infiel ao texto real
- ❌ Sem on_release	Perde informação temporal
- ❌ Arquivo reaberto por tecla	Ineficiente em I/O
- ❌ Sem persistência/stealth	Arquivo em disco, sem ofuscação
- ❌ Sem on_release	Não detecta key hold



         7. Reflexão: A Natureza do Código e sua Finalidade
- Este código é um espelho — ele não cria nada, não transforma dados, não resolve um problema. Ele apenas observa e registra.

- Há uma natureza profundamente passiva nesse tipo de software: ele não age sobre o mundo, age sobre a interface entre o mundo e a máquina. Cada tecla que um ser humano pressiona — uma palavra, uma senha, uma confissão digitada às 3 da manhã — passa por esse funil e vira bytes em um arquivo silencioso.

- Do ponto de vista da lógica de programação, o código é quase trivial: um listener, uma callback, um arquivo. Mas do ponto de vista da consequência, ele encarna uma das assimetrias mais poderosas da computação: o observador não precisa da permissão do observado. A máquina não distingue entre uma tecla digitada com inocência e uma digitada com segredo. O key.char não sabe que está capturando uma senha.

- É por isso que a compreensão desse código — a que vocês construíram neste laboratório — não é apenas um exercício técnico. É um ato de vigilância invertida: ao entender como o olho é construído, você aprende a se proteger dele. O keylogger é, em última análise, uma metáfora da própria computação: toda interface é um ponto de captura, e toda informação que passa por ela pode ser, em tese, interceptada.

A finalidade última desse código, então, não é capturar teclas. É ensinar a desconfiar de toda interface — e é essa desconfiar informada que separa o usuário que é vulnerável do profissional que é resiliente.


              Análise do Código: Keylogger com Exfiltração via E-mail
⚠️ NOTA DE ATENÇÃO: Análise com fins educativos em ambiente de laboratório. A exfiltração de dados capturados por keylogger para um servidor externo constitui agravante do crime do Art. 154-A e pode configurar também violação de sigilo de comunicações (Art. 154-B, CP).

- 1. Imports e Dependências
- from pynput import keyboard
- import smtplib
- from email.mime.text import MIMEText
- from threading import Timer

Módulo	Função
- pynput.keyboard	Captura global de eventos de teclado
- smtplib	Cliente SMTP para envio de e-mail
- MIMEText	Construção do corpo do e-mail em formato MIME
- threading.Timer	Execução de uma função após um intervalo, em thread separada

💡 Diferença do código anterior: O primeiro keylogger gravava em arquivo local. Este introduz a exfiltração remota — a fase de exfiltration do cyber kill chain.

-2. Estado Global e Configuração
- log = ""

- EMAIL_ORIGEM = 
- EMAIL_DESTINO = 
- SENHA_EMAIL = 

- Aspecto	Análise
- log (string global)	Buffer em memória que acumula teclas até o envio. Diferente do anterior, não há I/O por tecla — tudo fica em RAM até o timer disparar.
Credenciais em claro	A "senha" do Gmail (na verdade, uma app password) está hardcoded. Em malware real, isso seria ofuscado ou enviado via C2.
- Origem = Destino	Ambos são o mesmo endereço — confirma que é simulação de laboratório. Em cenário real, o destino seria o servidor do atacante (C2).
Segurança	Nenhuma ofuscação, sem criptografia, sem anti-forense. Puro código de ensino.

⚠️ Crítica de design: O uso de variáveis globais (global log) é uma anti-prática em Python. Em produção, o estado seria encapsulado em uma classe ou em nonlocal. Aqui, a simplicidade justifica o uso.

![alt text](<12 - keylogger-1-1.jpg>)

3.2. Pontos críticos
- Aspecto	Análise
- Timer(60, ...) recursivo	Cada chamada agenda a próxima. É um loop assíncrono sem while True — elegante, mas frágil: se a thread do Timer for matada, o ciclo para para sempre.
except Exception genérico	Captura qualquer erro (DNS, timeout, autenticação falha, quota). O print é inofensivo em laboratório, mas em malware real seria suprimido para não deixar rastro.
- log = "" fora do try	Mesmo se o envio falhar, o buffer é limpo. Isso significa que dados são perdidos em caso de erro de rede. Em malware real, o buffer só seria limpo após confirmação de entrega.
- if log:	Evita envio de e-mail vazio — boa prática, mas significa que se o usuário não digitar nada por 60s, nenhum e-mail é enviado (comportamento esperado).
- starttls()	Usa TLS sobre porta 587 (submissão). Não é criptografia de ponta a ponta — o conteúdo é legível pelo Gmail. Em malware real, usaria criptografia adicional (ex.: AES) antes do envio.

⚠️ Crítica de segurança: O print("erro ao enviar", e) é um rastro forense — em malware real, isso jamais existiria. Qualquer log de erro no console ou em arquivo é um ponto de detecção.


![alt text](<13 - keylogger-1-1.jpg>)

4.1. Comparação com o código anterior
- Aspecto	Keylogger v1 (arquivo)	Keylogger v2 (e-mail)
- Destino	Arquivo local (log.txt)	String em memória → e-mail
- I/O	Abre/fecha arquivo a cada tecla	Apenas concatenação em string (O(n) por tecla)
- Teclas especiais	Loga tab, esc, modificadores como [Key]	Ignora tudo exceto space, enter,  backspace
- backspace	Grava " " (espaço)	Grava "[<]" (mais fiel)
- Set IGNORAR	Presente	Removido — o else: pass cobre o mesmo caso
- Complexidade	~30 linhas	~15 linhas

💡 Evolução de design: A simplificação é intencional. O foco agora é a exfiltração, não a fidelidade do log. Menos código = menor superfície de detecção.

4.2. Problema da string global
- log += key.char  # ← O(n) a cada tecla!

- Em Python, strings são imutáveis. Cada += cria uma nova string e copia todos os caracteres anteriores. Para um log de 10.000 caracteres, a 10.000ª tecla copia 10.000 chars.

⚠️ Crítica de performance: Para logs longos, o correto seria usar io.StringIO ou uma list de caracteres com "".join() no momento do envio. Para um laboratório de 60s, o impacto é negligível.


      5. Bloco Principal — Inicialização
- with keyboard.Listener(on_press=on_press) as listener:
- enviar_email()
- listener.join()

Aspecto	Análise
- enviar_email()	Dispara o primeiro timer (agendado para 60s). A partir daí, a recursão via Timer mantém o ciclo.
- listener.join()	Bloqueia a thread principal. O listener e o timer rodam em threads separadas (gerenciadas pelo pynput e pelo threading respectivamente).
- Ordem de execução	O timer é iniciado antes do join() — se fosse depois, o programa travaria no join() e o timer nunca seria criado.


![alt text](<14 - keylogger-1-1.jpg>)

Modelo de concorrência: Duas threads independentes compartilham o estado global log sem lock. Isso é uma race condition potencial:

⚠️ Crítica de concorrência: Se o Timer estiver lendo log (montando o MIMEText) no exato momento em que on_press faz log += key.char, o resultado pode ser inconsistente. Na prática, o GIL do CPython mitiga o problema (operações de string são atômicas o suficiente), mas não é garantia de correção. Em malware real, isso seria irrelevante; em código de produção, exigiria um threading.Lock.


       7. Pontos Fortes e Fracos
- ✅ Simplicidade extrema	~40 linhas, fácil de auditar
- ✅ Sem I/O por tecla	Buffer em memória, mais discreto que gravar em disco a cada tecla
- ✅ starttls()	Conexão criptografada (TLS)
- ✅ Timer recursivo	Loop assíncrono sem while True
- ✅ backspace → "[<]"	Mais fiel que a v1
- ❌ Race condition	log compartilhado sem lock
- ❌ log = "" mesmo em erro	Perde dados se o envio falhar
- ❌ print de erro	Rastro forense inaceitável em malware real
- ❌ Timer frágil	Se a thread for matada, o ciclo para
- ❌ String imutável	O(n) por tecla (irrelevante em 60s, problemático em escala)
- ❌ Sem ofuscação	Credenciais em claro, sujeito legível


          8. Reflexão: A Natureza do Código e sua Finalidade
- Se o primeiro keylogger era um caderno de anotações — passivo, local, esquecido num canto do disco — este segundo é um corno de postal. Ele não apenas observa; envia. A tecla que o usuário pressiona deixa de ser apenas um registro local e se torna trânsito: dados que cruzam a rede, que passam por servidores de e-mail, que chegam a um destinatário que não é o autor.

- Há aqui uma mudança ontológica no código. O primeiro keylogger era um espelho — refletia o que estava à sua frente. Este é um canal — transforma a ação local em comunicação remota. E é exatamente essa transição — de observação para transmissão — que marca a passagem de um script de curiosidade para uma arma funcional.

- Do ponto de vista da lógica de programação, o que muda é a arquitetura de tempo: o código agora vive em dois ritmos simultâneos — o ritmo da digitação (contínuo, imprevisível) e o ritmo do timer (periódico, mecânico). O Timer é um relógio interno que impõe uma cadência ao caos da interação humana. A cada 60 segundos, o fluxo contínuo de teclas é cortado, empacotado e disparado — como um pulso cardíaco que converte sangue em batimento.

- A reflexão mais incômoda é esta: o código não sabe o que está fazendo. Não há uma linha que diga "isto é uma senha" ou "isto é uma mensagem de amor". O key.char é cego ao significado. E é essa cegueira que torna a computação simultaneamente poderosa e perigosa: a máquina não distingue entre o sagrado e o trivial. Ela apenas transporta.

- A finalidade última deste código, no contexto do laboratório, é mostrar que a defesa não pode ser apenas local. Um antivírus que escaneia o disco não vê o que está na memória. Um firewall que monitora o tráfego de rede sim — e é por isso que a medida do firewall contra conexões SMTP suspeitas, mencionada no material anterior, é a contraparte exata deste código. Entender o ataque é, literalmente, escrever a defesa.

O keylogger v2 não é um upgrade do v1. É uma revelação: mostra que o perigo nunca foi a captura — o perigo é o destino.



                  Captura enviada ao email 



![alt text](<6 - keylogger email..jpg>)


                       Prevenção e Detecção de Ameaças Digitais
- ⚠️ NOTA DE ATENÇÃO: Todo o conteúdo apresentado até aqui tem exclusivamente fins educativos. O uso de keyloggers, ransomwares ou qualquer malware fora de ambientes de testes controlados constitui crime no Brasil, tipificado no Art. 154-A do Código Penal (Lei nº 12.737/2012 – "Lei Carolina Dieckmann"), com pena de reclusão de 1 a 4 anos e multa (após alteração pela Lei nº 14.155/2021). ⁠ O objetivo é entender como o código funciona, saber como se proteger e conscientizar o público.

- ⚠️ NOTA DE ATENÇÃO: Compreender o funcionamento interno de um keylogger nos prepara para reconhecê-lo em sistemas reais. ⁠ No entanto, a atuação em incidentes de verdade exige a atuação de um analista de segurança — alguém que sabe onde olhar, como monitorar e como responder. Nosso papel aqui é impedir que código malicioso rode em um sistema real.

1. Contexto do Laboratório
-Como profissionais de cibersegurança, esta é a parte mais importante do curso.

- Neste laboratório, criamos simulações de malware, ransomware e keylogger. Demonstramos todo o operacional dessas armas digitais dentro de um ambiente controlado, cobrindo as fases de:

- Ocultação (evitar detecção)
- Exfiltração de dados (envio de informações roubadas)
- Persistência (manter acesso mesmo após reinicialização)
- Agora falaremos da parte mais importante: como impedir e detectar esse tipo de ameaça. ⁠ Abaixo, apresentamos medidas fundamentais usadas no dia a dia, tanto em ambientes corporativos quanto no uso pessoal.

          2. Primeira Camada: Antivírus e Firewall
- ⚠️ NOTA DE ATENÇÃO: Esta é a medida mais básica — e a mais ignorada.

- Antivírus e firewall (de aplicação e/ou rede) sempre atualizados.
- O antivírus moderno vai muito além de uma simples lista de hashes de arquivos maliciosos. Ele analisa o comportamento dos programas, detecta padrões de ataque e bloqueia atividades suspeitas.
- O firewall (seja de sistema, seja de rede) controla o tráfego que entra e sai da máquina. No caso de um keylogger que envia dados por e-mail, um firewall bem configurado bloquearia conexões SMTP suspeitas vindas de um processo desconhecido.
- ⚠️ NOTA DE ATENÇÃO: O antivírus não fará milagres. Ele é apenas a primeira camada. É necessário um modelo de defesa em profundidade (defense in depth), com múltiplas camadas complementares.

         3. Segunda Camada: Detecção por Comportamento (EDR)
- A segunda camada de defesa é o monitoramento do comportamento dos aplicativos.

- Ferramentas de segurança modernas, como as soluções EDR (Endpoint Detection and Response), utilizam inteligência artificial e machine learning para detectar comportamentos anômalos.

Exemplo prático: um programa começa a acessar dezenas de arquivos e criptografá-los em sequência — comportamento típico de ransomware — mesmo que o arquivo não esteja em nenhuma lista de malware conhecido, sem hash catalogado ou assinatura para detecção.

💡 COMPLEMENTO: A detecção por comportamento é a tendência dominante na indústria de cibersegurança. Diferente da detecção por assinatura (que depende de um banco de dados atualizado), a detecção por comportamento identifica padrões de ação suspeitos, o que a torna eficaz contra ameaças zero-day (novas e ainda não catalogadas).

      4. Terceira Camada: Consciência do Usuário e Engenharia Social
- A próxima medida é voltada para a consciência do usuário.

- O que é Engenharia Social?
- Técnica de manipulação psicológica em que o atacante convence a vítima a realizar ações que comprometem a segurança. Inclui:

- Cuidado com anexos, links, e-mails e documentos suspeitos
- Pen drives maliciosos
- Acesso ilegítimo a contas
- Gestão de identidades e credenciais
- Qualquer técnica que envolva manipulação humana
- ⚠️ NOTA DE ATENÇÃO: Embora pareça pouco sofisticada, a engenharia social é extremamente eficaz em ambientes corporativos modernos.

      Caso Real: Roubos de US$ 6,34 Bilhões na Binance (Outubro/2026)
- O ataque à Binance, o maior roubo de criptomoedas já registrado, é o exemplo perfeito de engenharia social em larga escala:

- Fase 1 (Junho/2026): Um engenheiro da equipe Wallet DevOps baixou uma cópia adulterada do Homebrew (gerenciador de pacotes do macOS) ao procurar uma ferramenta de IA para codificação. ⁠
- Fase 2 (Setembro/2026): Um segundo engenheiro foi contatado em uma plataforma de emprego por um suposto "diretor de projeto". ⁠ Após duas entrevistas simuladas (uma com um "RH" que compartilhou fotos pessoais em redes sociais, outra com um "CEO" fictício), foi instruído a baixar uma "prova técnica" no computador corporativo. ⁠ O repositório substituiu um componente do pyenv por uma versão com backdoor. ⁠
- Fase 3 (29 de Outubro/2026): Usando a máquina comprometida e uma ferramenta interna de IA, os atacantes (atribuídos ao grupo TraderTraitor, vinculado à Coreia do Norte) acessaram as máquinas de mais dois engenheiros, obtiveram um token de deploy de containers e executaram um script no serviço de assinatura de carteiras da Binance — drenando US$ 6,34 bilhões em cerca de 2 horas e 41 minutos. ⁠
- 💡 COMPLEMENTO: O malware usado evadiu o endpoint protection da Binance e os atacantes removeram evidências forenses. ⁠ Isso demonstra que nenhuma ferramenta de detecção substitui a consciência do usuário e o controle de acesso.

             Por que o fator humano é o elo mais fraco?
- O elo mais fraco da segurança sempre será o fator humano.
- Devido a isso, é necessário treinamento contínuo dos usuários para evitar cair em técnicas de engenharia social que evoluem constantemente.
- No caso da Binance, foi criada uma falsa agência de recrutamento, com agentes treinados, perfis sociais convincentes e um ambiente totalmente controlado pelo atacante. ⁠
- 💡 COMPLEMENTO: Medidas complementares para reduzir o risco de engenharia social:

- Autenticação Multifator (MFA) em todas as contas críticas
- Política de menor privilégio (principle of least privilege)
- Verificação de identidade por um segundo canal antes de ações sensíveis
- Proibição de download de software em máquinas corporativas sem aprovação do time de segurança

                   5. Quarta Camada: Isolamento e Segmentação
- Por fim, utilizar ambientes isolados tanto para testes quanto para serviços de missão crítica:

- Segmentação de redes — separar redes corporativas, de convidados, IoT e de servidores em VLANs ou sub-redes distintas
- Máquinas virtuais — executar software não confiável em VMs isoladas
- Sandbox — ambientes controlados para análise de arquivos suspeitos
- Compartmentalização de sistemas e redes
- ⚠️ NOTA DE ATENÇÃO: A compartmentalização dificulta a escalonamento de privilégios, mas não o evita totalmente. Um atacante com acesso a uma máquina pode, em tese, encontrar caminhos laterais. A segmentação reduz o blast radius (raio de impacto) de um comprometimento.

💡 COMPLEMENTO: A estratégia de "Zero Trust" (confiança zero) complementa a segmentação: nenhuma requisição é confiável por padrão, mesmo se venha de dentro da rede. Toda comunicação deve ser autenticada e autorizada.

                         6. Considerações Finais
- A melhor defesa contra malware não é um antivírus, um firewall, uma ferramenta de detecção ou uma máquina virtual — mas sim o conhecimento acumulado e a experiência prática em laboratório.

- Hoje vocês deram um grande salto de conhecimento: reconhecem o funcionamento interno de um malware a nível de código, sabem como ele age, como se oculta no sistema, como detectá-lo e como evitá-lo.

- É essa consciência que diferencia um usuário comum de um profissional de cibersegurança.

                         Agradecimentos
- Isadora Ferrão, PhD (Pentest)
- Denilson Bonatti (Linux e Redes)
- Cassiano Ricardo de Oliveira Peres (Redes & Ethical Hacker)
- Banco Santander
- DIO – Digital Innovation One
- E a todos os professores que possibilitaram o enriquecimento deste curso e material de estudo.
- Um grande abraço do cyber-prepper, e que as chamas do trabalho duro estejam acesas em vossos corações. 🔥