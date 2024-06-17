<p align="center">
<img src="https://i.pinimg.com/736x/17/80/e2/1780e2a5db25aff5fd9ed38b1be533c6.jpg" width=1100px alt="Alt Text">
</p>

## 1. Introdução 

Bem-vindo à Wiki desenvolvida como parte do trabalho da disciplina de Redes II, oferecida no curso de Ciência da Computação do IFMA e ministrada pelo Professor Paulo Henrique. Esta plataforma foi cuidadosamente concebida com o propósito central de registrar minuciosamente todas as etapas da implementação do Windows Server. Seja você um iniciante curioso ou um entusiasta experiente, aqui encontrará um recurso abrangente e de fácil acesso para entender e dominar os meandros desse sistema operacional essencial em ambientes de rede.

Ao navegar por esta Wiki, você mergulhará em informações detalhadas e recursos essenciais, cuidadosamente selecionados para enriquecer sua compreensão sobre a configuração e administração do Windows Server. Desde a instalação inicial até a implementação avançada de serviços e políticas de rede, nosso objetivo é fornecer não apenas um guia prático, mas também uma visão aprofundada dos conceitos fundamentais que sustentam a infraestrutura de servidores Windows.


***

## 2. Recursos utilizados:
* **Máquina Virtual (VM):** Utilizar uma plataforma de virtualização, como VMware Workstation, VirtualBox ou Hyper-V, para criar uma máquina virtual onde o Windows Server 2016 será instalado e configurado. A VM permite simular um ambiente de servidor sem a necessidade de hardware físico dedicado.
> **link para download da Máquina Virtual**: https://www.virtualbox.org/wiki/Downloads

* **ISO do Windows Server 2016:** Baixar a imagem de disco (ISO) do Windows Server 2016 a partir do site oficial da Microsoft ou de outras fontes confiáveis. Essa ISO será usada para instalar o sistema operacional na máquina virtual, seguindo os procedimentos adequados de instalação.

> **Link para download da ISO:** https://www.microsoft.com/pt-br/evalcenter/download-windows-server-2016

![image](https://github.com/Mareanx/windows-server-/assets/104228036/32d03496-cebe-4f98-b7d8-d5db845a8fdc)



***
## 3. Especificação do Computador: 
* 13ª geração Intel® Core™ i5-13450HX (10-core, cache de 20MB, até 4.6GHz)
* Memória RAM: 16GB DDR5 (2x8GB) 4800MT/s
* Placa de Vídeo: NVIDIA® GeForce® RTX™ 3050, 6GB GDDR6
* Armazenamento: SSD de 512GB PCIe NVMe M.2
* Sistema Operacional: Linux Ubuntu 22.04


***


## 4. Configurando a Máquina Virtual

 O primeiro passo para estabelecer o servidor é preparar a nossa máquina virtual para virtualização. Para isso, é necessário acessar a opção "Novo" para iniciar o processo de configuração da máquina virtual.

![Captura de tela de 2024-06-13 16-50-29](https://github.com/Mareanx/windows-server-/assets/104228036/2f8b9a8f-96cd-40fd-9b27-7d1512327118)

Ao clicar em novo irá aparecer as configurações necessárias para virtualização

![Captura de tela de 2024-06-13 16-57-29](https://github.com/Mareanx/windows-server-/assets/104228036/eaa09e49-e5d2-4696-b841-c2face49b036)

primeiro é preciso colocar um nome na máquina

![Captura de tela de 2024-06-13 16-57-57](https://github.com/Mareanx/windows-server-/assets/104228036/f5802e2d-014e-45bd-809c-04d31e31e979)

e em seguida é apenas prosseguir 


![Captura de tela de 2024-06-13 16-58-04](https://github.com/Mareanx/windows-server-/assets/104228036/f65b3802-7a78-448a-9b39-0a5aec549e60)

![Captura de tela de 2024-06-13 16-58-13](https://github.com/Mareanx/windows-server-/assets/104228036/3e283793-69be-4a7d-9f58-dc169ec9c7eb)

![Captura de tela de 2024-06-13 16-58-42](https://github.com/Mareanx/windows-server-/assets/104228036/4623dff2-ca9d-446d-9b20-aa0865fe869b)

![Captura de tela de 2024-06-13 16-58-48](https://github.com/Mareanx/windows-server-/assets/104228036/4494290c-c75b-4595-8467-2e667fa5a610)

![Captura de tela de 2024-06-13 16-58-58](https://github.com/Mareanx/windows-server-/assets/104228036/dbd1039f-2497-4d9e-a9da-2c6c68c65c70)

Após a execução desses passos a máquina virtual estará criada, porém ainda é preciso seguir mais alguns passos


![Captura de tela de 2024-06-13 16-59-09](https://github.com/Mareanx/windows-server-/assets/104228036/e2b914d4-707e-42db-b766-1105a28a8bd9)

Para adicionar a ISO é preciso ir até a opção "iniciar" e clicar no ícone ao lado da barra de seleção

![Captura de tela de 2024-06-13 17-12-13](https://github.com/Mareanx/windows-server-/assets/104228036/c21405a4-1b1c-4be0-85b7-b27074b9ad18)

Depois disso ira aparecer a seguinte janela: 

![Captura de tela de 2024-06-13 16-59-40](https://github.com/Mareanx/windows-server-/assets/104228036/44553c1b-22ed-47f0-93c2-24f16401d7d9)

Agora basta clicar em "acrescentar" e selecionar a ISO a partir do local ela foi instalada: 

![Captura de tela de 2024-06-13 16-59-50](https://github.com/Mareanx/windows-server-/assets/104228036/97369355-68ad-4ab4-a8da-c7be15bb550d)

 >  ⚠️ **Importante!!:se você estiver usando Linux e a ISO não seja reconhecida inicialmente será necessário renomear o nome do arquivo deixando o .ISO minúsculo, assim como está representado na imagem**

***

## 5. Inicializando a Virtualização da ISO

Após finalizar os passos anteriores você terá a seguinte tela: 

![Captura de tela de 2024-06-13 17-22-36](https://github.com/Mareanx/windows-server-/assets/104228036/8d958936-ec56-41b6-b776-fd043140bfc9)

Configure da forma que achar melhor e prossiga

![Captura de tela de 2024-06-13 17-22-44](https://github.com/Mareanx/windows-server-/assets/104228036/8725be25-c8ba-433c-bca9-97c15c63c2e2)

Clique em "install now" para começar a instalação

![Captura de tela de 2024-06-13 17-22-54](https://github.com/Mareanx/windows-server-/assets/104228036/005fcd1e-7bfb-4e5f-9fac-d83728157d75)

A partir desse ponto, você terá as seguintes opções: 
![Captura de tela de 2024-06-13 17-23-04](https://github.com/Mareanx/windows-server-/assets/104228036/f992adeb-e305-45b8-bf6b-447af568864c)

Nesse caso como eu queria com interface gráfica eu optei pela segunda opção

>  ⚠️ **Importante!!!: a opção escolhida definirá se vai ter interface gráfica ou não** 

***


## 6. Personalizando configurações


Após a conclusão dos passos anteriores você terá a seguinte tela: 

![Captura de tela de 2024-06-13 17-40-49](https://github.com/Mareanx/windows-server-/assets/104228036/9aa32a4f-c145-4fb2-b2b6-c21c764adae6)

Escolha uma senha segura e finalize

Prontinho, o passo de virtualização está completo 

![Captura de tela de 2024-06-13 17-47-06](https://github.com/Mareanx/windows-server-/assets/104228036/8f88c218-6921-4e68-8030-d218343f50e1)


***


## 7. Visão Geral

Após seguir todas as instruções anteriores, você será apresentado à seguinte tela inicial.

![Captura de tela de 2024-06-14 04-52-37](https://github.com/Mareanx/windows-server-/assets/104228036/e87314a8-a304-441f-b4d4-ec9c848db2ad)

Caso o Server Manager não tenha sido inicializado inicialmente, basta acessar o ícone do Windows localizado no canto direito da tela e iniciar o Server Manager.


![Captura de tela de 2024-06-14 05-08-49](https://github.com/Mareanx/windows-server-/assets/104228036/484e211b-f6f7-403d-81c1-810f694ecd8d)


Quando o serviço for inicializado você verá um Dashboard. 

![Captura de tela de 2024-06-14 05-13-26](https://github.com/Mareanx/windows-server-/assets/104228036/9a14d084-53fc-4efa-b90f-73d5a1c9ce5d)

Na barra localizada no canto direito da tela teremos os serviços que usaremos durante todo o percurso: **Dashboard**, **Local Server**, **All Servers** e o **File and Storage Services**

* O **Dashboard** do Windows Server é uma ferramenta central que fornece uma visão geral do status e desempenho do servidor. Ele oferece acesso rápido a informações importantes, como notificações de eventos, status de serviços, uso de recursos do sistema, tarefas administrativas comuns e links para ferramentas de administração. O Dashboard facilita o monitoramento e a administração do servidor, permitindo que os administradores visualizem e gerenciem rapidamente as operações essenciais do sistema.

* O **"Local Server"** no Windows Server é uma ferramenta que permite aos administradores configurar e gerenciar as configurações básicas do servidor diretamente na máquina local. Ele oferece acesso rápido a configurações importantes, como configurações de firewall, configurações de atualização automática, configurações de identificação do servidor, configurações de data e hora, configurações de rede e acesso remoto, entre outros. O Local Server simplifica o processo de administração do servidor, centralizando as configurações fundamentais em uma única interface de fácil acesso.

![Captura de tela de 2024-06-14 05-22-53](https://github.com/Mareanx/windows-server-/assets/104228036/e5175e97-fb9f-481e-84fb-9b883a416aa0)

* O **"All Servers"** é uma funcionalidade do Windows Server Manager que permite aos administradores visualizar e gerenciar vários servidores de forma centralizada a partir de uma única interface. Ele é especialmente útil em ambientes onde há vários servidores implantados e é necessário monitorar e administrar todos eles de maneira eficiente. Com o "All Servers", os administradores podem verificar o status de vários servidores, revisar alertas e notificações, executar tarefas de administração em massa e automatizar processos de gerenciamento em toda a infraestrutura de servidor. Isso simplifica significativamente a administração de sistemas distribuídos, economizando tempo e esforço.

![Captura de tela de 2024-06-14 05-26-51](https://github.com/Mareanx/windows-server-/assets/104228036/c90e0f65-63ae-49ff-b111-c0d3eafd4f71)

* Os **"File and Storage Services"** (Serviços de Arquivos e Armazenamento) são um conjunto de recursos e funcionalidades oferecidos pelo Windows Server para gerenciamento de dados e armazenamento em rede. Esses serviços permitem que os administradores configurem e gerenciem compartilhamentos de arquivos, armazenamento em bloco, serviços de armazenamento de arquivos, replicação de arquivos, serviços de iSCSI e etc.

![Captura de tela de 2024-06-14 05-29-42](https://github.com/Mareanx/windows-server-/assets/104228036/0ff290c3-0b1d-4d42-a4d1-6ec16c1bc85c)

***

## 8. Atualizando

Antes de prosseguir com as configurações, é necessário fazer uma atualização, essa etapa tem grande importância, o windows desatualizado fica propenso a ataque de invasores, para isso vamos até windows update (basta ir na barra de pesquisa do windows e procurar pelo nome).


![Captura de tela de 2024-06-14 05-37-22](https://github.com/Mareanx/windows-server-/assets/104228036/6632f745-9b63-4bdd-b97f-4967f3183ccd)

> ⚠️ **Importante!!!**: em casos de teste em máquina virtual só atualize se tiver espaço alocado em disco suficiente.


![Captura de tela de 2024-06-14 05-44-38](https://github.com/Mareanx/windows-server-/assets/104228036/80e0ff2f-bdc3-4be6-bae8-151b0f9af35e)


![Captura de tela de 2024-06-14 05-45-55](https://github.com/Mareanx/windows-server-/assets/104228036/edc7c19b-e6ae-42e6-bb6c-016a3c579c7e)

![Captura de tela de 2024-06-14 05-50-57](https://github.com/Mareanx/windows-server-/assets/104228036/9d0ecdad-b366-4176-b35f-7b483e9ce590)


***


Com todas as atualizações feitas vamos começar as configurações iniciais, como **Nome**, **Hora** e **IP**

### Configurando o nome 

Para configurar o nome vá até Local Server e clique Computer name, em seguida clique em change 

![Captura de tela de 2024-06-14 08-51-28](https://github.com/Mareanx/windows-server-/assets/104228036/a15842a5-5ea3-4633-9305-3a401a7b3992)


![Captura de tela de 2024-06-14 09-03-05](https://github.com/Mareanx/windows-server-/assets/104228036/431feb52-bb29-4d9e-8fce-15f7e87d63d8)

Após clicar em change aparecerá a seguinte tela 


![Captura de tela de 2024-06-14 09-17-49](https://github.com/Mareanx/windows-server-/assets/104228036/2cdf550b-d4c0-446c-94f6-bd1190686fc2)

Para nomear eu coloquei "SRVIFMAMARIANA" no qual SRV representa o nome server, "IFMA" a instituição de ensino e MARIANA, que é meu nome (criei o server em questão).

Quando as alterações de nome forem aplicadas, irá aparecer que é necessário reiniciar 

![Captura de tela de 2024-06-14 09-18-48](https://github.com/Mareanx/windows-server-/assets/104228036/a9f19291-609b-4c7b-a1aa-bb7ec28e5da0)

![Captura de tela de 2024-06-14 09-20-49](https://github.com/Mareanx/windows-server-/assets/104228036/35fc59ec-d40b-4965-878c-acd3f6888a47)

Depois da reinicialização ser concluída as alterações terão sido aplicadas e o nome do computador será o escolhido por você. 

![Captura de tela de 2024-06-14 09-21-45](https://github.com/Mareanx/windows-server-/assets/104228036/bdaafd5c-5515-43d4-a389-1e8e7a90050d)


***
### Configurando a hora

Agora que finalizamos o processo de configuração do nome do computador, é crucial configurar corretamente o relógio. Embora possa parecer um passo trivial, a precisão do relógio é de extrema importância, especialmente em servidores. Isso se deve ao fato de que todos os registros do sistema, como logs de eventos e auditorias, dependem da hora correta. Se as horas estiverem desajustadas, podem ocorrer problemas de sincronização de eventos. Além disso, a correção desses problemas é dificultada quando os registros de log contêm informações incorretas sobre o momento em que ocorreram os eventos. Portanto, garantir a acurácia do relógio é essencial para a integridade e a eficiência do sistema como um todo. Para isso iremos em **Time Zone**


![Captura de tela de 2024-06-14 18-09-32](https://github.com/Mareanx/windows-server-/assets/104228036/f85fa7c3-693c-4055-91e3-e1e12836a37f)


Vá até change date and time e coloque a o local no qual você irá operar, no meu caso como a configuração de data e hora já estavam no horário de Brasília não foi preciso fazer alterações. 

![Captura de tela de 2024-06-14 18-10-46](https://github.com/Mareanx/windows-server-/assets/104228036/51cacb5d-4fd7-4791-b58f-b272dd69a6c7)

![Captura de tela de 2024-06-14 18-15-54](https://github.com/Mareanx/windows-server-/assets/104228036/917c9023-03a5-4845-9559-ff3229944baa)

![Captura de tela de 2024-06-14 18-09-32](https://github.com/Mareanx/windows-server-/assets/104228036/8905cc93-59ec-48bd-853a-9fded67a4552)


Agora vá até **Internet Time** e clique em **Change Settings**


![Captura de tela de 2024-06-14 18-17-59](https://github.com/Mareanx/windows-server-/assets/104228036/35d1eb80-c216-45ab-a6f9-7f41bba9f421)

Vamos alterar o servidor do **time.windows.com** para **time.nist.gov** porque o servidor da NIST (Instituto Nacional de Padrões e Tecnologia dos Estados Unidos) é frequentemente preferido devido à sua precisão e confiabilidade na sincronização de tempo. Ele fornece serviços de tempo via Internet usando o protocolo Network Time Protocol (NTP), o que é crucial para manter a precisão do relógio do seu sistema, especialmente se você precisa de sincronização precisa para aplicações sensíveis ao tempo ou para garantir que os registros de data e hora sejam precisos em computadores e redes.

![Captura de tela de 2024-06-14 18-56-45](https://github.com/Mareanx/windows-server-/assets/104228036/5d42041a-01f6-4a91-b6c2-2e55fd2669c5)


![Captura de tela de 2024-06-15 18-46-22](https://github.com/Mareanx/windows-server-/assets/104228036/753a3358-b110-4b25-99e6-75c4edebe0a6)

Após concluir a alteração, clique em "OK".


![Captura de tela de 2024-06-15 18-47-41](https://github.com/Mareanx/windows-server-/assets/104228036/00e66405-be58-44c7-918a-d924de95bf22)

Em seguida aperte em "Ok" novamente para fechar a janela e concluir o processo de alteração. 


![Captura de tela de 2024-06-15 18-50-09](https://github.com/Mareanx/windows-server-/assets/104228036/41e2d399-981a-42e6-bff8-f2c157afcc1e)


***

### Configurando o IP

Agora vamos configurar o IP. Para isso, vá até "Ethernet".

![Captura de tela de 2024-06-15 18-56-18](https://github.com/Mareanx/windows-server-/assets/104228036/648a7bd8-7d91-4ee8-9a56-fd1f64ebf8ad)

Clicando no botão esquerdo do mouse irá aparecer algumas opções

![Captura de tela de 2024-06-15 18-58-02](https://github.com/Mareanx/windows-server-/assets/104228036/b2935f9a-f499-4d61-b675-fc21be286738)

Vá até properties 

![Captura de tela de 2024-06-15 18-58-28](https://github.com/Mareanx/windows-server-/assets/104228036/913aac19-4721-4ee2-a920-287c6fcb7a92)


![Captura de tela de 2024-06-15 19-02-19](https://github.com/Mareanx/windows-server-/assets/104228036/29627a6f-6fd5-4c30-b89d-401ba173fa63)

Procure **IPV4** e vá até properties novamente


![Captura de tela de 2024-06-15 19-05-05](https://github.com/Mareanx/windows-server-/assets/104228036/9eadc1c8-7db5-426c-b0ee-f0b7a0b0ada2)

![Captura de tela de 2024-06-15 19-05-25](https://github.com/Mareanx/windows-server-/assets/104228036/5f0fd764-74a6-4244-a44c-df2667e9f806)

Para um servidor, algumas considerações específicas devem ser feitas em relação às configurações de rede

Minhas configurações ficaram da seguinte maneira: 

|   endereço ip |  192.168.5.227 |
| ------------ | ------------ |
|  **máscara de sub-rede** | **255.255.255.0**  |
|  **gateway padrão** | **192.168.5.1**  |
|  **DNS preferencial** | **127.0.0.1**  |
|  **DNS alternativo** | **1.1.1.1**  |

#### ⚠️ Considerações sobre as configurações de IP

1. **Endereço IP (192.168.5.227):**

* Para um servidor, é importante atribuir um endereço IP estático que não mude frequentemente, para garantir que outros dispositivos na rede possam se conectar a ele de forma consistente. O endereço IP escolhido (192.168.5.227) é adequado, desde que seja configurado como estático no servidor e não seja usado por outros dispositivos.

2. **Máscara de Sub-rede (255.255.255.0):**

* A máscara de sub-rede 255.255.255.0 é comum em redes locais e permite que o servidor se comunique com outros dispositivos na mesma rede local (192.168.1.x). Certifique-se de que todos os dispositivos na mesma rede tenham a mesma máscara de sub-rede para uma comunicação adequada.

3. **Gateway Padrão (192.168.5.1):**

* O gateway padrão (192.168.5.1) deve ser configurado corretamente para que o servidor possa acessar redes externas, como a Internet, se necessário. Certifique-se de que o roteador ou dispositivo associado a esse endereço esteja configurado corretamente para rotear o tráfego do servidor para fora da rede local, se necessário.

4. **DNS Preferencial (127.0.0.1):**

* Configurar o DNS preferencial como 127.0.0.1 significa que o servidor usará seu próprio serviço de DNS local para resolver nomes de domínio. Isso pode ser adequado se o servidor estiver executando um serviço de DNS local para resolução de nomes dentro da rede.

5. **DNS Alternativo (1.1.1.1):**

* Usar o DNS alternativo (1.1.1.1) da Cloudflare pode ser uma escolha válida como backup para o DNS local. Isso garante que, se o servidor não puder resolver um nome de domínio usando seu próprio serviço de DNS local, ele tentará usar o DNS público da Cloudflare para obter essa resolução.


Com todas as configurações feitas, clique em "Ok"

![Captura de tela de 2024-06-16 08-33-53](https://github.com/Mareanx/windows-server-/assets/104228036/caeff9db-da95-49e1-aa76-6c2c8a8dbf27)


#### ⚠️ Considerações de Segurança para Servidores Windows
Ao configurar e manter um servidor Windows, é essencial adotar práticas de segurança rigorosas para proteger dados sensíveis, garantir a estabilidade operacional e prevenir ataques cibernéticos. Aqui estão algumas considerações fundamentais:

**Windows Defender e Windows Firewall**
> O Windows Defender é uma ferramenta antivírus integrada que oferece proteção contra malware, vírus e outras ameaças. Manter o Windows Defender ativado e configurado para atualizações automáticas é crucial para manter seu servidor protegido contra ameaças emergentes.

> O Windows Firewall controla o tráfego de rede, filtrando conexões não autorizadas e protegendo o servidor contra invasões. Desativar o firewall pode expor seu servidor a ataques, portanto, é recomendável mantê-lo ativado e configurado conforme as políticas de segurança da rede.

**IE Enhanced Security Configuration**
> A configuração de segurança aprimorada do Internet Explorer reforça a proteção contra sites maliciosos e downloads não seguros, restringindo a atividade do navegador em zonas de segurança específicas. Manter essa configuração ativada ajuda a mitigar riscos associados ao uso da web no servidor.

**Atualizações de Software**
> Manter seu servidor Windows atualizado é fundamental para corrigir vulnerabilidades de segurança, melhorar o desempenho e garantir a compatibilidade com novos softwares e serviços. Configurar atualizações automáticas ou realizar verificações regulares por novas atualizações são práticas recomendadas para mitigar riscos de segurança.


***

## 9.Serviços IIS e FTP em Servidores Windows

O Internet Information Services (IIS) e o File Transfer Protocol (FTP) são componentes essenciais em ambientes de servidor Windows, oferecendo funcionalidades críticas para hospedagem web e transferência de arquivos. Aqui estão detalhes importantes sobre esses serviços:

### 9.1 **Internet Information Services (IIS)**
O IIS é um servidor web da Microsoft que permite hospedar e gerenciar sites, aplicativos web e serviços. Ele oferece suporte a diversos protocolos, como HTTP, HTTPS, FTP, SMTP e NNTP, tornando-o versátil para diferentes necessidades de hospedagem e desenvolvimento web.

**Funcionalidades Principais:**

* Hospedagem de Sites e Aplicativos: Permite publicar e gerenciar sites e aplicativos web através de uma interface intuitiva e robusta.

* Suporte a Diferentes Protocolos: Além do HTTP/HTTPS, o IIS suporta FTP para transferência de arquivos, SMTP para envio de emails e outros protocolos conforme configurado.

* Configuração de Segurança Avançada: Oferece recursos avançados de segurança, incluindo autenticação integrada do Windows, certificados SSL/TLS e controle granular de acesso por meio de ACLs (Listas de Controle de Acesso).

* Monitoramento e Diagnóstico: Inclui ferramentas para monitorar o desempenho do servidor, diagnosticar problemas e otimizar a operação de sites e aplicativos hospedados.

### 9.2 **File Transfer Protocol (FTP)**

O FTP é um protocolo padrão para transferência de arquivos entre sistemas conectados em rede, permitindo o acesso e a manipulação de arquivos de forma eficiente e segura. No contexto de servidores Windows, o FTP é frequentemente integrado ao IIS para facilitar a administração de conteúdo e a colaboração de arquivos.

**Funcionalidades Principais:**

* Transferência de Arquivos: Permite enviar e receber arquivos de e para o servidor de forma rápida e eficiente.

* Gerenciamento de Diretórios: Facilita a organização e o gerenciamento de diretórios e arquivos no servidor através de operações como upload, download, renomeação e exclusão de arquivos.

* Segurança de Transferência: Oferece opções de segurança, como autenticação de usuário e transferência criptografada (FTP seguro - FTPS), para proteger dados sensíveis durante a transmissão.

* Integração com o IIS: Pode ser configurado como um serviço adicional no IIS para fornecer funcionalidades de FTP junto com hospedagem web e outros serviços.


***

### 9.3 Instalando

Vá até o **Dashboard**

![Captura de tela de 2024-06-16 07-02-48](https://github.com/Mareanx/windows-server-/assets/104228036/4a243c65-c33a-4fda-9e13-62172279b0dc)

Clique em **Manage** e em seguida clique em  **Add Roles e Features**

![Captura de tela de 2024-06-16 07-04-54](https://github.com/Mareanx/windows-server-/assets/104228036/a857202a-c12d-46e7-b3c4-38a6328c7d84)

Ao clicar em  **Add Roles e Features** irá aparecer algumas recomendações, como já fizemos todas selecione a checkbox com "Skip this page by default" para essa tela não aparecer novamente e em seguida aperte "Next" 
 
![Captura de tela de 2024-06-16 07-22-49](https://github.com/Mareanx/windows-server-/assets/104228036/b943262c-fe59-4ff5-8a39-7844d8665e6f)

![Captura de tela de 2024-06-16 07-27-05](https://github.com/Mareanx/windows-server-/assets/104228036/52e0ccd4-238e-4f0f-8eb1-aad91c7244ff)

Como a instalação será feita na nossa máquina local vamos clicar em "Next" novamente

![Captura de tela de 2024-06-16 07-29-14](https://github.com/Mareanx/windows-server-/assets/104228036/bf268c96-34b1-4744-b5e4-c10a0cb72075)

Agora você deverá selecionar em qual servidor a instalação será feita, como é no nosso servidor clique em "Next" 

![Captura de tela de 2024-06-16 07-30-26](https://github.com/Mareanx/windows-server-/assets/104228036/30d71dee-eaf7-407a-ac6f-0418fa27bd46)

Nesse momento irá aparecer uma lista de todas as funções que estão disponíveis para nosso servidor, cada uma dessas funções tem uma pequena descrição ao lado, como nosso objetivo é instalar o IIS, vamos selecionar ele 

![Captura de tela de 2024-06-16 07-35-27](https://github.com/Mareanx/windows-server-/assets/104228036/436d09ca-a9bc-4ecc-8fde-343179b9da6e)


![Captura de tela de 2024-06-16 07-36-01](https://github.com/Mareanx/windows-server-/assets/104228036/7e180409-18db-4b83-b2d1-4ce8e0916472)

Clique em "Add Features"

![Captura de tela de 2024-06-16 07-36-01](https://github.com/Mareanx/windows-server-/assets/104228036/9228574d-f295-4c4f-ba8d-99696f72442b)

e em seguida clique em "Next" 

![Captura de tela de 2024-06-16 07-39-10](https://github.com/Mareanx/windows-server-/assets/104228036/ba981c38-5aa5-4cec-a3d9-fe07b9086f80)

Após clicar em "Next" irá aparecer uma lista de features caso seja preciso, caso não seja, basta prosseguir normalmente em "Next"

![Captura de tela de 2024-06-16 07-40-41](https://github.com/Mareanx/windows-server-/assets/104228036/9c861a76-2aca-42cc-b39f-2e1145ee19dc)

Ao prosseguir irá aparecer um resumo sobre o serviço que estamos instalando 

![Captura de tela de 2024-06-16 07-40-51](https://github.com/Mareanx/windows-server-/assets/104228036/e28a7e2f-29b0-4c96-a627-6d8dc75cb311)

Clique em "Next", a partir desse ponto vai aparecer uma lista de recursos que vamos instalar junto da nossa função 

![Captura de tela de 2024-06-16 07-44-43](https://github.com/Mareanx/windows-server-/assets/104228036/7d08b927-a603-4e78-98ad-6f6176e6870e)

Selecione os recursos desejados, incluindo **FTP** para ser instalado junto 

![Captura de tela de 2024-06-16 07-47-29](https://github.com/Mareanx/windows-server-/assets/104228036/d37ef6e7-5aaa-4bbf-aefc-04d2ea9be55c)

![Captura de tela de 2024-06-16 07-48-09](https://github.com/Mareanx/windows-server-/assets/104228036/48f2a859-962b-46f2-b45e-da09eb3d885c)

![Captura de tela de 2024-06-16 07-48-33](https://github.com/Mareanx/windows-server-/assets/104228036/a7802d88-3cf8-464f-9747-14e591884212)

Agora aperte em "Next" e aparecerá um resumo da instalação

![Captura de tela de 2024-06-16 07-53-11](https://github.com/Mareanx/windows-server-/assets/104228036/4902a654-d77d-493e-8dae-07a655c9bc67)

Antes de prosseguirmos para a próxima parte do tutorial, iremos realizar a exportação das configurações do sistema. Esta etapa é crucial para garantir a transparência e a conformidade em auditorias de sistemas, proporcionando um relatório detalhado de tudo que foi instalado e configurado.

Procure pela opção "Export Configuration Settings" ou similar no menu de configurações.

![Captura de tela de 2024-06-16 07-53-33](https://github.com/Mareanx/windows-server-/assets/104228036/d0e62d89-9755-4d11-b195-df2d2c3d4f70)

Execução da Exportação:

![Captura de tela de 2024-06-16 07-58-19](https://github.com/Mareanx/windows-server-/assets/104228036/4cfc65f0-c390-4923-9e98-2e753ed9acd9)

Salvamento do Relatório:
Escolha o local onde deseja salvar o arquivo de relatório gerado. Recomenda-se um local seguro e de fácil acesso para referência futura.

![Captura de tela de 2024-06-16 07-59-15](https://github.com/Mareanx/windows-server-/assets/104228036/03e9552c-cdde-4990-999d-c3689a73cd9e)

### 9.4 **Benefícios da Exportação de Configurações:**

* **Auditoria de Conformidade:** Fornece um registro detalhado de todos os componentes e configurações instalados, facilitando auditorias de conformidade e garantindo a transparência das operações.

* **Backup de Configuração:** Serve como backup das configurações atuais do sistema, permitindo restaurações rápidas em caso de necessidade.

* **Análise de Segurança:** Permite revisar e analisar as configurações para identificar potenciais vulnerabilidades ou áreas que necessitem de ajustes de segurança.

**Realizando a exportação das configurações do sistema de forma regular, você fortalece a governança de TI e assegura que seu ambiente esteja configurado de maneira adequada e segura para operações contínuas.**

Depois de Salvar o arquivo clique em **"Install"**

![Captura de tela de 2024-06-16 08-04-29](https://github.com/Mareanx/windows-server-/assets/104228036/6c832727-29c7-4a27-ad21-76bb0baf3cfa)

![Captura de tela de 2024-06-16 08-04-37](https://github.com/Mareanx/windows-server-/assets/104228036/d5972031-e936-4c7e-8371-945181782d79)

![Captura de tela de 2024-06-16 08-04-43](https://github.com/Mareanx/windows-server-/assets/104228036/eb64d32e-db42-4565-aa7b-e296cfcbe7e5)

Após a instalação ser concluída basta apertar em **Close**

![Captura de tela de 2024-06-16 08-07-12](https://github.com/Mareanx/windows-server-/assets/104228036/69740a7a-4633-493d-9f8f-145f56669406)

![Captura de tela de 2024-06-16 08-09-05](https://github.com/Mareanx/windows-server-/assets/104228036/3ba3239f-ec1c-41b2-9cc1-8e1a8d7bfc8d)

![Captura de tela de 2024-06-16 08-11-19](https://github.com/Mareanx/windows-server-/assets/104228036/bc0b23b1-7485-452b-a04f-0becebad1417)

Para verificar se tudo está funcionando corretamente basta colocar o IP da sua maquina no navegador. Se estiver tudo ok irá aparecer a seguinte tela: 

![Captura de tela de 2024-06-16 08-50-35](https://github.com/Mareanx/windows-server-/assets/104228036/516bb258-f576-4693-b751-03e656beb940)


***

### 9.5 Configurações

Para acessar as configurações vá até **"Tools"** 

![Captura de tela de 2024-06-16 09-45-56](https://github.com/Mareanx/windows-server-/assets/104228036/d6f4129f-75f9-4071-b54b-f337ae747c13)

Depois procure pelo serviço IIS 

![Captura de tela de 2024-06-16 09-47-02](https://github.com/Mareanx/windows-server-/assets/104228036/9eba3122-2d95-4e6e-b901-26aabf4fc8fe)

Após clicar no serviço em questão irá abrir a seguinte tela:

![Captura de tela de 2024-06-16 09-48-04](https://github.com/Mareanx/windows-server-/assets/104228036/731cb200-8c39-4fb1-838b-d2970e26f687)

Na barra lateral terá **start page** e o nome do nosso servidor, clique no nome do servidor e com isso irá aparecer as configurações que podemos fazer em nossa função IIS

![Captura de tela de 2024-06-16 09-49-44](https://github.com/Mareanx/windows-server-/assets/104228036/509c395a-2c89-4c90-88fa-3a84a3be9c83)

Vá até o nome do servidor e clique no botão esquerdo do mouse para aparecer opções como Add Website e Add FTP site

![Captura de tela de 2024-06-16 09-55-49](https://github.com/Mareanx/windows-server-/assets/104228036/b2da3701-da3b-44a1-ac0f-f988a0e9bc80)

Indo até **Default Web Site** e indo até **Default Document** é possível visualizar os padrões do site

![Captura de tela de 2024-06-16 09-56-10](https://github.com/Mareanx/windows-server-/assets/104228036/cb7cbb7c-6137-4bc9-bf95-69edcf8e5894)


![Captura de tela de 2024-06-16 09-56-34](https://github.com/Mareanx/windows-server-/assets/104228036/dd35e35a-7ebd-42e2-bd6c-bb1edeb24f19)

Aqui está a localização da pasta onde os arquivos do site entregue pelo servidor são armazenados: C:\inetpub\wwwroot.

[localizaçãodapastaroot.webm](https://github.com/Mareanx/windows-server-/assets/104228036/f69e92e9-f13c-4b6d-8eb6-ecffb04f2b0e)

Agora vamos voltar até **Default Web Sites** e ir até **Authentication**

![Captura de tela de 2024-06-16 10-13-27](https://github.com/Mareanx/windows-server-/assets/104228036/4303e944-8ba8-49ed-9137-44fe8f9bded6)

![Captura de tela de 2024-06-16 10-13-37](https://github.com/Mareanx/windows-server-/assets/104228036/4fb637ac-9698-47cb-ae1d-ef089200bd67)

É possível habilitar ou editar a opção ASP.NET no servidor IIS (Internet Information Services).


![Captura de tela de 2024-06-16 10-15-12](https://github.com/Mareanx/windows-server-/assets/104228036/c8ce1e26-bc50-46b7-b97b-b744761b0cb6)

Isso pode ser muito útil para diversos propósitos e benefícios:

> Executar Aplicações Web Dinâmicas: ASP.NET é uma estrutura poderosa para desenvolvimento de aplicações web dinâmicas e robustas. Habilitando ASP.NET, você pode hospedar e executar aplicações web que utilizam tecnologias como Web Forms, MVC (Model-View-Controller), Web API, entre outras.

> Suporte a Linguagens de Programação: ASP.NET suporta várias linguagens de programação, incluindo C#, Visual Basic.NET, F#, etc. Isso oferece flexibilidade para desenvolvedores escolherem a linguagem mais adequada às suas necessidades.

> Integração com o Ambiente Microsoft: Como parte do ecossistema Microsoft, ASP.NET se integra bem com outras tecnologias da Microsoft, como SQL Server, Azure, Active Directory, entre outras.

> Escalabilidade e Desempenho: ASP.NET é conhecido por sua escalabilidade e desempenho. Ele oferece recursos avançados para otimização de desempenho, gerenciamento de estado, cache, e muito mais, o que é essencial para aplicações web que recebem alto tráfego.

> Segurança Avançada: ASP.NET inclui recursos robustos de segurança, como autenticação integrada do Windows, suporte para SSL/TLS, proteção contra ataques CSRF (Cross-Site Request Forgery) e XSS (Cross-Site Scripting), entre outros.

Agora iremos adicionar um novo web site para isso siga as instruções do vídeo abaixo:

[Gravação de tela de 16-06-2024 10:28:50.webm](https://github.com/Mareanx/windows-server-/assets/104228036/ebe0b3c0-d02f-4110-883d-e8019a421ed9)

Pronto, com o novo web site adicionado, vamos criar um index.html para ser exibido em nosso site: 

[Gravação de tela de 16-06-2024 10:36:47.webm](https://github.com/Mareanx/windows-server-/assets/104228036/43027086-1dfa-4fbe-9875-cdac1423923e)

Agora iremos liberar nossa porta 8080 para que outras máquinas possam acessar nosso web site: 

 
[Gravação de tela de 16-06-2024 10:46:41.webm](https://github.com/Mareanx/windows-server-/assets/104228036/9209fe6b-da1a-465c-8f00-46680122cee8)

Tudo Ok

![Captura de tela de 2024-06-16 10-50-37](https://github.com/Mareanx/windows-server-/assets/104228036/2e177e8b-a104-40c1-a5bf-f3d809e83862)

Agora vamos criar nosso certificado ssl auto assinado


[Gravação de tela de 16-06-2024 10:54:18.webm](https://github.com/Mareanx/windows-server-/assets/104228036/2489a376-6f05-4224-9efd-21e4fe9a558f)

Vamos adicionar esse certificado a nosso web site: 

[Gravação de tela de 16-06-2024 10:57:53.webm](https://github.com/Mareanx/windows-server-/assets/104228036/8222b960-76bb-4e8e-9525-71b2f155325a)

Quando um certificado é autoassinado, sem autenticação por uma autoridade certificadora reconhecida, os navegadores podem considerar o site como inseguro. No entanto, é possível prosseguir com segurança, basta clicar em "continue to this website"

![Captura de tela de 2024-06-16 11-01-54](https://github.com/Mareanx/windows-server-/assets/104228036/b0cc5685-7f47-4aa6-b079-e1888b73c7e2)

![Captura de tela de 2024-06-16 11-02-06](https://github.com/Mareanx/windows-server-/assets/104228036/4ebf3660-683b-4ef5-a5ed-f0aee4386eb3)

Aqui podemos ver nosso certificado: 

![Captura de tela de 2024-06-16 11-04-58](https://github.com/Mareanx/windows-server-/assets/104228036/a4925f33-f142-49de-bcf0-b9df659e467f)

Pra finalizar vamos em **IP adress and Domain Restrictions**, lá podemos adicionar ou remover domínios.

[Gravação de tela de 16-06-2024 12:15:43.webm](https://github.com/Mareanx/windows-server-/assets/104228036/b20a3b3b-01bd-4a9c-97d7-d14715d2acd0)


***

## 10. Implementação e Funcionalidades do Samba no Servidor Windows Server

### **10.1 Sobre**

O Samba é uma implementação de software livre do protocolo SMB/CIFS, projetada principalmente para sistemas operacionais Unix-like, como Linux. Este serviço é fundamental para facilitar a interoperabilidade entre sistemas Linux/Unix e plataformas Windows, permitindo o compartilhamento eficiente de arquivos e recursos de rede em ambientes mistos.

### **10.2 Funcionalidades Principais do Samba:**

**Compartilhamento de Arquivos e Recursos:**
* Permite compartilhar diretórios e arquivos entre computadores em uma rede local.
* Oferece controle de acesso baseado em permissões para garantir a segurança dos dados compartilhados.

> **Integração com Sistemas Windows:**

* Facilita a integração de sistemas Unix-like como membros de domínios Windows.
* Utiliza o protocolo SMB/CIFS para assegurar a compatibilidade e o acesso transparente aos recursos compartilhados.

> **Funcionalidade de Servidor de Domínio:**

* Pode ser configurado como um controlador de domínio, proporcionando funções similares ao Active Directory da Microsoft.
* Suporta autenticação centralizada de usuários, gerenciamento de políticas e outras funcionalidades administrativas.

> **Suporte a Protocolos de Rede:**

* Além do SMB/CIFS, suporta protocolos como LDAP, Kerberos e DNS, essenciais para integração e segurança na rede.

### **10.3 Instalação**

Se você seguir os passos do vídeo, o serviço será instalado corretamente. Certifique-se de acompanhar cada etapa com atenção para garantir uma configuração adequada e funcional do serviço conforme demonstrado no vídeo.

[Gravação de tela de 16-06-2024 12:43:41.webm](https://github.com/Mareanx/windows-server-/assets/104228036/eac79219-93fd-42b0-949e-ff49dcd75648)

### 10.4 **Configuração**

Para fazer as configurações necessárias vamos até Tools e em seguida clique em File Server Resource Manager aonde você terá a seguinte tela: 

![Captura de tela de 2024-06-16 13-19-12](https://github.com/Mareanx/windows-server-/assets/104228036/84152cf4-f108-4454-bc84-7e58423ad255)

![Captura de tela de 2024-06-16 13-19-55](https://github.com/Mareanx/windows-server-/assets/104228036/c9a6d46d-38ce-4079-a7ad-ea6c814fc51f)

É nessa tela que faremos todas as configurações necessárias. 

### 10.5 Gerenciamento de Quotas no Sistema de Arquivos

O Gerenciamento de Quotas permite aos administradores de sistema definir limites de utilização de recursos para pastas específicas, controlando, por exemplo, a quantidade máxima de espaço que uma pasta pode conter. Esta funcionalidade é essencial para manter o controle sobre o uso de armazenamento e evitar que um único usuário ou aplicativo monopolize os recursos do sistema.

##### **Funcionalidades do Gerenciamento de Quotas:**

**Definição de Limites de Armazenamento:**
> Permite estabelecer limites precisos de espaço em disco para diretórios específicos.
Os limites podem ser configurados em termos de MB, GB ou qualquer unidade de medida de armazenamento adequada às necessidades do ambiente.

**Controle Granular por Usuário ou Grupo:**
> As quotas podem ser aplicadas a usuários individuais ou a grupos, proporcionando flexibilidade na administração de recursos compartilhados.
Isso permite ajustar as políticas de uso de espaço conforme as exigências organizacionais e de segurança.

**Monitoramento e Relatórios:**
> Facilita o acompanhamento do uso de armazenamento por diretório, usuário ou grupo.
Relatórios detalhados ajudam os administradores a entender padrões de uso e tomar decisões informadas sobre a alocação de recursos.

**Implementação em Ambientes Corporativos:**
> O Gerenciamento de Quotas é especialmente útil em ambientes corporativos onde o controle de custos e o uso eficiente de recursos de TI são fundamentais.
> É parte integrante das práticas de governança de dados e conformidade regulatória.

![Captura de tela de 2024-06-16 13-28-31](https://github.com/Mareanx/windows-server-/assets/104228036/902e4d0f-1221-4bc5-a6eb-1d4687915393)

### 10.6 Quota Templates: Explicação e Utilização

Os "Quota Templates" são modelos pré-definidos de quotas que simplificam e agilizam o processo de aplicação de limites de utilização de recursos em sistemas de arquivos. Este recurso é particularmente útil em ambientes de TI onde é necessário aplicar consistentemente políticas de gestão de armazenamento em diversos diretórios ou unidades de armazenamento.

##### **Funcionalidades dos Quota Templates:**

**Padronização de Políticas de Quotas:**

> Os Quota Templates permitem definir configurações de quota com base em necessidades comuns ou padrões de uso observados na organização.
Isso garante que todas as pastas ou diretórios configurados com um determinado template sigam as mesmas regras de limitação de espaço e de utilização.

**Facilidade de Implementação:**

> Ao utilizar templates, os administradores podem aplicar quotas consistentes de forma rápida e eficiente em múltiplos diretórios ou unidades de armazenamento.
> Reduz a necessidade de configurar manualmente quotas individuais, economizando tempo e minimizando erros de configuração.

**Configurações Personalizáveis:**

> Embora baseados em modelos pré-definidos, os Quota Templates podem ser ajustados para atender às necessidades específicas de diferentes departamentos, grupos de usuários ou tipos de dados.
> Permitem personalizar limites de armazenamento, tipos de alertas e outros parâmetros conforme exigências organizacionais.

**Gestão Centralizada:**

> A gestão dos templates geralmente é realizada por ferramentas administrativas que oferecem uma visão centralizada e controle sobre as políticas de quotas aplicadas na infraestrutura de armazenamento.
> Facilita a monitorização contínua e a revisão das políticas de quotas para garantir conformidade e eficiência operacional.

![Captura de tela de 2024-06-16 13-31-41](https://github.com/Mareanx/windows-server-/assets/104228036/4e0689aa-f954-436b-a5fb-00bcdd3aea98)

### 10.7 Gerenciamento de Restrição de Arquivos e Regras de File Screens

O "File Screens Management" e "File Screens" são recursos essenciais para administradores de sistemas que precisam impor políticas restritivas sobre os tipos de arquivos que podem ser armazenados em diretórios específicos. Esses recursos permitem configurar e aplicar regras detalhadas para controlar o conteúdo dos arquivos e proteger a integridade e segurança dos dados armazenados.

#### **Funcionalidades do File Screens Management:**

**Restrição de Tipos de Arquivos:**
> Permite especificar quais tipos de arquivos são permitidos ou proibidos em diretórios específicos.
> As regras podem ser configuradas para aceitar apenas tipos de arquivos específicos (por exemplo, documentos de texto, imagens) ou para bloquear tipos de arquivos potencialmente perigosos (como executáveis ​​ou scripts).

**Definição de Exceções:**
> Além de regras de inclusão, é possível configurar exceções para permitir determinados tipos de arquivos que seriam normalmente bloqueados.
> Isso proporciona flexibilidade ao permitir o armazenamento de tipos de arquivos específicos que podem ser essenciais para operações comerciais, ao mesmo tempo em que mantém a segurança geral do sistema.

**Configuração de Alertas e Notificações:**
> Os administradores podem configurar alertas e notificações automáticas quando tentativas de violação das regras são detectadas.
Isso ajuda na detecção precoce de atividades suspeitas ou não conformes, permitindo uma resposta rápida e mitigação de potenciais ameaças.

![Captura de tela de 2024-06-16 13-37-16](https://github.com/Mareanx/windows-server-/assets/104228036/0fda5ab0-9d67-4b06-86b8-a0edffa88c2a)

![Captura de tela de 2024-06-16 13-37-28](https://github.com/Mareanx/windows-server-/assets/104228036/b012086e-ab8d-4519-b963-d3c2eb57f2fb)

### 10.8 File Screens Templates: Simplificando o Controle de Arquivos

Os File Screens Templates são recursos essenciais para administradores de sistemas que precisam aplicar políticas consistentes de controle sobre os tipos de arquivos armazenados em diretórios específicos. Estes templates oferecem opções pré-configuradas que simplificam o processo de implementação de regras de File Screens. Caso necessário, também é possível criar configurações personalizadas para atender às necessidades específicas da organização.

#### **Funcionalidades dos File Screens Templates:**

**Configurações Prontas para Uso:**
> Os templates oferecem opções pré-definidas que podem ser aplicadas diretamente para impor restrições comuns sobre os tipos de arquivos permitidos ou bloqueados em diretórios. Isso proporciona uma maneira rápida e fácil de implementar políticas de segurança consistentes em toda a infraestrutura de armazenamento.

**Criação de Templates Personalizados:**
> Caso as configurações pré-definidas não atendam às necessidades específicas da organização, os administradores podem criar seus próprios templates personalizados.
> Este processo envolve a definição de regras detalhadas, como permitir apenas certos tipos de arquivos ou bloquear tipos específicos que representem potenciais ameaças de segurança.

**Flexibilidade na Implementação:**
> Os templates permitem que as políticas de File Screens sejam facilmente replicadas e ajustadas conforme necessário em diferentes diretórios ou unidades de armazenamento.
> Isso garante consistência na aplicação das regras de segurança de dados em toda a organização, independentemente do tamanho ou complexidade da infraestrutura de TI.

![Captura de tela de 2024-06-16 13-39-17](https://github.com/Mareanx/windows-server-/assets/104228036/5864820d-9e39-49d6-8d69-678f62a14c96)

![Captura de tela de 2024-06-16 13-47-29](https://github.com/Mareanx/windows-server-/assets/104228036/a3a24542-103b-48f9-90c5-8be878edf17f)


### 10.9 **Reports Storage Management**

Agora, no Reports Storage Management, configuramos os relatórios que o servidor irá gerar sobre as atividades registradas, o que é crucial para auditoria em caso de problemas.

**Configurações Disponíveis:**
> Local de Armazenamento dos Relatórios: Permite especificar o local para armazenar os relatórios, que pode ser um caminho local ou um caminho de rede compartilhado.

> Agendamento de Relatórios: Configura agendamentos para a geração automática de relatórios sobre o uso e as cotas de arquivos, que são executados periodicamente conforme configurado.

> Configuração de Notificações: Habilita notificações por e-mail para alertar administradores sobre eventos específicos relacionados ao uso e às cotas de arquivos. Por exemplo, notificações podem ser configuradas para avisar quando uma cota de arquivo atingir um limite específico.

> Personalização de Relatórios: Oferece opções para personalizar os relatórios gerados pelo Gerenciador de Recursos de Servidor de Arquivos. Isso inclui a seleção de tipos de relatórios, especificação dos dados a serem incluídos e personalização do formato dos relatórios.

> Essas funcionalidades são essenciais para garantir a monitoração eficaz e a conformidade através dos registros detalhados fornecidos pelo servidor.


[Gravação de tela de 16-06-2024 13:53:10.webm](https://github.com/Mareanx/windows-server-/assets/104228036/ba12c668-fff0-4a2d-b9db-33d94ff73b21)

![Captura de tela de 2024-06-16 13-59-55](https://github.com/Mareanx/windows-server-/assets/104228036/6f9c966d-0a6c-402f-a612-b2191b83d4b4)

### 10.10 Monitoramento em Tempo Real com File Management Tasks
![Captura de tela de 2024-06-16 13-59-55](https://github.com/Mareanx/windows-server-/assets/104228036/6f9c966d-0a6c-402f-a612-b2191b83d4b4)


No File Management Tasks, você pode monitorar em tempo real todas as atividades que estão ocorrendo no servidor de arquivos. Esta funcionalidade é essencial para administradores de sistema e equipes de TI, pois oferece uma visão detalhada das operações que estão sendo executadas no momento. Aqui estão alguns pontos importantes sobre essa ferramenta:

> Visibilidade em Tempo Real: Você pode ver instantaneamente quaisquer ações ou processos que estão acontecendo no servidor de arquivos. Isso inclui operações de criação, modificação, exclusão de arquivos, além de acessos e transferências de dados.

> Monitoramento de Atividades Críticas: É possível identificar e monitorar atividades críticas, como alterações em arquivos sensíveis, acesso não autorizado ou tentativas de modificação de configurações importantes do sistema.

> Auditoria e Segurança: A capacidade de visualizar as atividades em tempo real também é crucial para fins de auditoria e segurança. Administradores podem rapidamente detectar comportamentos incomuns ou potenciais ameaças à segurança do servidor.

> Resolução de Problemas: Se houver problemas operacionais ou de desempenho, o monitoramento em tempo real permite uma rápida identificação e resolução, minimizando o impacto nos usuários e na continuidade dos serviços.

> Histórico de Atividades: Além de monitorar em tempo real, muitas plataformas oferecem a capacidade de revisar um histórico detalhado de atividades anteriores, o que é valioso para análises retrospectivas e investigações pós-incidentes.

> Em resumo, o File Management Tasks não apenas proporciona visibilidade imediata das operações atuais no servidor de arquivos, mas também desempenha um papel fundamental na manutenção da segurança, conformidade e eficiência operacional do ambiente de TI.

Como não tem ninguém usando está vazio. 

![Captura de tela de 2024-06-16 13-58-47](https://github.com/Mareanx/windows-server-/assets/104228036/93080f12-e81a-4763-8e67-0bfc4c71d712)

### 10.11 Criando uma Pasta Compartilhada no File and Storage Service

Agora, vamos retornar ao gerenciador do servidor e acessar File and Storage Service > Shares para criar nossa pasta compartilhada. Se já houver algumas pastas compartilhadas no seu servidor, elas serão exibidas aqui. No entanto, se estiver começando do zero, esta área estará vazia.



![Captura de tela de 2024-06-16 14-03-24](https://github.com/Mareanx/windows-server-/assets/104228036/62310439-eb46-4686-ab6f-c8431988459c)

![Captura de tela de 2024-06-16 14-03-34](https://github.com/Mareanx/windows-server-/assets/104228036/50e2e622-92fc-4bd4-855b-f7bbabd616eb)

![Captura de tela de 2024-06-16 14-03-46](https://github.com/Mareanx/windows-server-/assets/104228036/7a986f69-2966-4c41-9590-848f145032f5)

Nesta etapa, vamos optar por criar um compartilhamento SMB - Advanced para acessar todas as configurações disponíveis:

![Captura de tela de 2024-06-16 14-06-24](https://github.com/Mareanx/windows-server-/assets/104228036/547b74ff-8cb2-4361-ba31-7db7ccf5bcc3)

Ao configurar o compartilhamento de pasta, escolha um caminho personalizado seguindo estes passos:

**Selecionando Type a custom path:** Na tela de configuração do compartilhamento, escolha a opção "Type a custom path" para especificar um caminho personalizado para a pasta que deseja compartilhar.

**Clicando em Browser:** Após selecionar "Type a custom path", clique no botão "Browser" para navegar pelo sistema de arquivos e escolher a pasta que deseja compartilhar.

Essa abordagem permite selecionar uma pasta específica que você deseja compartilhar através do SMB - Advanced, garantindo que apenas o conteúdo desejado seja acessível aos usuários autorizados na rede.

![Captura de tela de 2024-06-16 14-08-57](https://github.com/Mareanx/windows-server-/assets/104228036/69821741-14eb-4ff0-b426-9005ad8b60b3)

Vamos prosseguir com a criação da pasta na raiz do sistema e selecioná-la para compartilhamento:

**Criando a Pasta COMPARTILHAMENTO:** Primeiro, na raiz do sistema de arquivos, clique com o botão direito do mouse e selecione "New Folder". Nomeie a pasta como "COMPARTILHAMENTO".

**Selecionando a Pasta: **Após criar a pasta "COMPARTILHAMENTO", avance para o assistente de configuração do compartilhamento. Clique em "Select Folder" para localizar e selecionar a pasta recém-criada.

Este procedimento permitirá configurar a pasta como um compartilhamento SMB - Advanced, proporcionando acesso e controle detalhados sobre o compartilhamento na rede.

![Captura de tela de 2024-06-16 14-11-39](https://github.com/Mareanx/windows-server-/assets/104228036/152b838a-c927-4e5f-905f-b1c46809e4b7)

![Captura de tela de 2024-06-16 14-12-02](https://github.com/Mareanx/windows-server-/assets/104228036/d58b078d-de1b-4a7c-8ca0-4cfb141490ae)

Selecione a pasta e prossiga. 

![Captura de tela de 2024-06-16 14-13-15](https://github.com/Mareanx/windows-server-/assets/104228036/15dd9a6b-4798-4631-83ba-f153243e4918)

Se desejar coloque uma descrição na pasta. 

![Captura de tela de 2024-06-16 14-14-18](https://github.com/Mareanx/windows-server-/assets/104228036/86a19d08-f19d-4135-8236-be5785d0e0cd)

### 10.12 **Configurando Opções Avançadas do Compartilhamento**

Nesta etapa, vamos configurar as opções avançadas para o compartilhamento SMB - Advanced:

>  **Enable Access-based Enumeration (Habilitar Enumeração Baseada em Acesso):** Essa opção controla a visibilidade dos arquivos e pastas com base nas permissões de acesso dos usuários. Ao habilitá-la, apenas os itens para os quais o usuário tem permissão serão visíveis ao navegar pelo compartilhamento.

> **Allow caching of share (Permitir o cache do compartilhamento):** Permite que os arquivos do compartilhamento sejam armazenados em cache nos clientes que acessam o compartilhamento. Isso pode melhorar significativamente o desempenho e a velocidade de acesso aos arquivos, especialmente em ambientes com muitos acessos repetidos aos mesmos arquivos.

> **Encrypt Data Access (Acesso de Dados Criptografado):** Ao habilitar esta opção, os dados acessados no compartilhamento de pasta serão criptografados durante a transmissão pela rede. Isso ajuda a proteger a confidencialidade dos dados contra interceptações não autorizadas.

Certifique-se de que todas essas opções estejam ativadas de acordo com os requisitos de segurança e desempenho do seu ambiente. Isso garantirá que o compartilhamento de pasta seja configurado com as melhores práticas de segurança e otimização.


![Captura de tela de 2024-06-16 14-17-07](https://github.com/Mareanx/windows-server-/assets/104228036/d70e4d63-e5f7-4019-989d-2955bec00b96)

Para personalizar as permissões de usuário no compartilhamento SMB - Advanced, siga estes passos:

**Clicando em Customize Permissions:** Na tela de configuração do compartilhamento, localize a opção "Customize Permissions" e clique nela.
Este passo permitirá que você defina permissões específicas para diferentes usuários ou grupos que acessarão o compartilhamento de pasta. A personalização das permissões é crucial para garantir que apenas os usuários autorizados tenham acesso aos recursos necessários, promovendo assim a segurança e a conformidade com as políticas de acesso da sua organização.

Ao clicar em "Customize Permissions", você poderá configurar as permissões de leitura, gravação, execução, entre outras, de acordo com as necessidades operacionais e de segurança da sua rede.

![Captura de tela de 2024-06-16 14-20-00](https://github.com/Mareanx/windows-server-/assets/104228036/104b43ec-b0c3-4792-92b7-4bb6eed0ac39)

Para remover todas as permissões herdadas na janela de personalização de permissões:

Clique em Disable Inheritance: Primeiro, clique em "Disable Inheritance". Isso interromperá a herança de permissões de diretórios pai para o diretório atual.

Clique em Remove all inherited permissions from this object: Em seguida, clique em "Remove all inherited permissions from this object". Isso removerá todas as permissões que foram herdadas do diretório pai ou de qualquer outra fonte.

Esse procedimento é útil quando você deseja começar com um conjunto limpo de permissões e configurá-las especificamente para o compartilhamento de pasta atual, sem herdar quaisquer configurações de permissão de outros locais no sistema de arquivos.

Certifique-se de revisar cuidadosamente as novas permissões que serão configuradas após remover as herdadas, garantindo que apenas os usuários e grupos necessários tenham acesso adequado aos recursos compartilhados.

![Captura de tela de 2024-06-16 14-20-10](https://github.com/Mareanx/windows-server-/assets/104228036/97a22df6-10bb-4c9b-a964-16dc8f163c11)

![Captura de tela de 2024-06-16 14-20-20](https://github.com/Mareanx/windows-server-/assets/104228036/8c1c4bdb-3dd4-46b7-82e3-db253ec8d76d)


![Captura de tela de 2024-06-16 14-22-49](https://github.com/Mareanx/windows-server-/assets/104228036/96a10d62-b2b3-4d9e-bf25-384955cc1995)

Depois de selecionar a segunda opção: 

![Captura de tela de 2024-06-16 14-25-25](https://github.com/Mareanx/windows-server-/assets/104228036/e2c8d48f-8e22-4e19-b8c2-642d97fb64da)

Após remover as permissões herdadas, siga os próximos passos para adicionar novas permissões:

Clique em "Add": Na janela de personalização de permissões, clique no botão "Add".

**Selecionar um Principal:** Em seguida, clique em "Select a principal". Isso abrirá uma nova janela onde você poderá selecionar os usuários ou grupos aos quais deseja conceder permissões.

**Escolha "Advanced":** Na nova janela, escolha a opção "Advanced". Isso permitirá configurar permissões detalhadas para os usuários ou grupos selecionados.

Esse processo de adicionar novos principais e configurar permissões avançadas é fundamental para garantir que apenas os usuários autorizados tenham acesso ao compartilhamento de pasta e que as permissões sejam configuradas de acordo com as políticas de segurança da sua organização.

![Captura de tela de 2024-06-16 14-28-40](https://github.com/Mareanx/windows-server-/assets/104228036/c8fa741a-7416-4aeb-8e0b-719d328e1d06)

Para selecionar o tipo de usuário na janela "Advanced", siga os passos abaixo após clicar em "Find Now":

**Clique em "Find Now":** Após abrir a janela "Advanced", clique no botão "Find Now". Isso irá listar todos os usuários e grupos disponíveis no diretório ativo ou no sistema local, dependendo das configurações do seu ambiente.

**Selecionar o Tipo de Usuário:** Após clicar em "Find Now", você verá uma lista de usuários e grupos disponíveis. Você pode selecionar o tipo de usuário desejado (por exemplo, usuários locais, grupos do domínio, etc.) dependendo das necessidades de concessão de permissões.

**Escolha de Usuários ou Grupos:** Selecione os usuários ou grupos específicos aos quais deseja conceder permissões. Você pode clicar em cada entrada para visualizar detalhes adicionais e escolher os principais apropriados para configurar as permissões.



![Captura de tela de 2024-06-16 14-30-38](https://github.com/Mareanx/windows-server-/assets/104228036/209cc0ed-5aa0-48f3-926c-07fd562ece50)

![Captura de tela de 2024-06-16 14-31-32](https://github.com/Mareanx/windows-server-/assets/104228036/d1dc1621-02b0-44c1-a80b-8ddc6e7f7a0b)

Após selecionar todas as opções clique em OK

![Captura de tela de 2024-06-16 14-35-42](https://github.com/Mareanx/windows-server-/assets/104228036/d7c6b4cb-27ac-49b0-a6d8-cbc21ee7a62b)


![Captura de tela de 2024-06-16 14-36-37](https://github.com/Mareanx/windows-server-/assets/104228036/d72e5ec0-0f1f-4908-ae1d-4f5567619c81)

Agora é em OK novamente e ir prosseguindo em Next. 

![Captura de tela de 2024-06-16 14-37-47](https://github.com/Mareanx/windows-server-/assets/104228036/c6aab6c9-311f-49b3-b927-54635423aad3)

Na tela Quota é possível usar template e definir uma quantidade padrão de volume de arquivos que podem ser compartilhados 

![Captura de tela de 2024-06-16 14-38-08](https://github.com/Mareanx/windows-server-/assets/104228036/d228bd13-ee74-4e1a-b6a7-01c33ffcd597)

Prossiga

![Captura de tela de 2024-06-16 14-40-15](https://github.com/Mareanx/windows-server-/assets/104228036/28d7c7f2-1f65-4226-a96d-73fd994ab0ba)

![Captura de tela de 2024-06-16 14-40-24](https://github.com/Mareanx/windows-server-/assets/104228036/f736355f-9fa5-4806-9a96-d939d93e16eb)

Prontinho!!!

![Captura de tela de 2024-06-16 14-40-37](https://github.com/Mareanx/windows-server-/assets/104228036/38bbdef9-6be3-4cf3-8034-5ab80ad510d0)

Agora podemos ver a pasta sendo compartilhada. 

![Captura de tela de 2024-06-16 14-43-57](https://github.com/Mareanx/windows-server-/assets/104228036/1134703d-d4ac-4f3e-a440-051cfb198e9a)


***


## 11. Visão Geral do Protocolo DHCP

Dynamic Host Configuration Protocol (DHCP) é um protocolo fundamental em redes de computadores que facilita a automação da configuração de endereços IP e outros parâmetros de rede para dispositivos conectados. Aqui estão os principais aspectos e funcionalidades do DHCP:

**Funcionamento Básico:**
> Atribuição Dinâmica de Endereços IP: DHCP permite que dispositivos obtenham automaticamente um endereço IP válido ao se conectar à rede, evitando conflitos e simplificando a gestão de endereços.

> Configuração de Parâmetros de Rede: Além do endereço IP, o DHCP fornece máscara de sub-rede, gateway padrão, servidores DNS e outros parâmetros de rede essenciais.

> Redução de Sobrecarga Administrativa: Automatizando a atribuição de endereços IP e configuração de rede, DHCP reduz a carga administrativa, especialmente em redes grandes ou com alta rotatividade de dispositivos.

**Componentes Principais:**
> DHCP Server (Servidor DHCP): Gerencia e distribui configurações de rede para dispositivos clientes que solicitam conexão à rede.

> DHCP Client (Cliente DHCP): Dispositivos que solicitam configurações de rede do servidor DHCP para se conectar à rede.

> DHCP Relay (Relay DHCP): Encaminha solicitações DHCP de clientes para servidores DHCP remotos quando não há servidor DHCP local.

**Processo de Alocação de Endereços IP:**
> Discovery (Descoberta): Cliente DHCP envia pacotes para localizar servidores DHCP disponíveis na rede.

> Offer (Oferta): Servidor DHCP responde com uma oferta de configuração, incluindo um endereço IP disponível e parâmetros de rede.

> Request (Requisição): Cliente DHCP formaliza a solicitação da oferta de configuração recebida do servidor DHCP.

> Acknowledgement (Reconhecimento): Servidor DHCP concede o endereço IP e confirma a configuração solicitada pelo cliente.

**Benefícios do DHCP:**
> Eficiência e Escalabilidade: Automatiza a gestão de endereços IP em redes complexas, reduzindo erros e melhorando a eficiência operacional.

> Flexibilidade: Permite reconfigurações dinâmicas e movimento de dispositivos dentro da rede sem intervenção manual.

> Prevenção de Conflitos: Evita conflitos de endereços IP ao garantir que cada dispositivo receba um endereço único.

O DHCP é essencial para a operação eficiente de redes modernas, proporcionando uma gestão simplificada de configurações de rede e melhorando a experiência do usuário ao automatizar processos de configuração de rede.

### Instalando 

Ao instalar o servidor DHCP, é crucial não fechar imediatamente após a conclusão da instalação, pois há uma configuração adicional importante a ser realizada:

[Gravação de tela de 16-06-2024 15:10:56.webm](https://github.com/Mareanx/windows-server-/assets/104228036/5306c253-8b13-4e83-8ec6-6c4fbc4f8277)

![Captura de tela de 2024-06-16 15-13-10](https://github.com/Mareanx/windows-server-/assets/104228036/80a6aa76-cdfd-4c21-b4f6-1dbf37c2316c)

### Configurando

Ao acessar as configurações de DHCP em Tools > DHCP, você terá acesso à tela onde pode configurar e gerenciar o servidor DHCP. Aqui estão alguns dos aspectos principais que você pode configurar nesta tela:

> Escopos de DHCP: Defina os escopos de endereços IP que o servidor DHCP distribuirá aos clientes na rede. Isso inclui faixas de endereços IP disponíveis, máscara de sub-rede, gateway padrão e duração dos arrendamentos.

> Opções de Configuração: Configure opções adicionais de rede que serão fornecidas aos clientes DHCP, como servidores DNS, servidores WINS, servidores de tempo (NTP), etc.

> Reservas de IP: Crie reservas de IP para garantir que determinados dispositivos sempre recebam o mesmo endereço IP ao se conectarem à rede.

> Filtros e Exclusões: Configure filtros para excluir determinados dispositivos ou faixas de endereços da distribuição DHCP, se necessário.

> Monitoramento e Logs: Monitore o desempenho do servidor DHCP e revise logs para diagnosticar problemas ou acompanhar atividades.

Certifique-se de revisar e configurar essas opções conforme as necessidades específicas da sua rede para garantir uma distribuição eficiente e segura de endereços IP e configurações de rede para todos os dispositivos conectados.


![Captura de tela de 2024-06-16 15-16-54](https://github.com/Mareanx/windows-server-/assets/104228036/fad5fc01-8186-4385-91da-491dd2b7506b)


![Captura de tela de 2024-06-16 15-17-00](https://github.com/Mareanx/windows-server-/assets/104228036/8d2f7d06-435e-42da-ad8f-c3c1d6b89aa2)

Para configurar o serviço DHCP, siga os passos abaixo após clicar com o botão direito do mouse em IPv4 e selecionar "New Scope":

> Clique com o Botão Direito em IPv4: Na tela de configuração do DHCP, localize o IPv4, clique com o botão direito do mouse para abrir o menu de contexto.

> Selecione "New Scope": No menu que aparece, selecione a opção "New Scope". Isso iniciará o assistente para criação de um novo escopo DHCP.

Este procedimento permitirá definir os parâmetros essenciais para o escopo de endereços IP que o servidor DHCP distribuirá aos dispositivos na rede. Certifique-se de configurar corretamente as faixas de endereços IP, a máscara de sub-rede, o gateway padrão e outras opções necessárias para atender às necessidades específicas da sua rede.

![Captura de tela de 2024-06-16 15-18-59](https://github.com/Mareanx/windows-server-/assets/104228036/0a2582f5-f6d5-4401-8e3a-80b06d0280a8)

o criar um novo escopo DHCP, você terá a oportunidade de definir o nome e a descrição para facilitar a identificação e gerenciamento. Siga os passos abaixo para configurar essas informações:

**Nome do Escopo:** No assistente de criação do novo escopo DHCP, será solicitado que você forneça um nome descritivo para o escopo. Escolha um nome significativo que identifique claramente a função ou o propósito do escopo na sua rede.

**Descrição do Escopo:** Além do nome, você também poderá fornecer uma descrição opcional. A descrição pode incluir informações adicionais sobre o escopo, como sua finalidade específica, quais dispositivos devem receber os endereços IP dentro deste escopo, entre outros detalhes relevantes.

![Captura de tela de 2024-06-16 15-19-23](https://github.com/Mareanx/windows-server-/assets/104228036/505aaf19-525c-4801-95d3-03ee1a0ae26d)

![Captura de tela de 2024-06-16 15-20-21](https://github.com/Mareanx/windows-server-/assets/104228036/033cfb6c-6b3a-4a6a-a44c-584f9c089abe)

Agora vamos configurar a faixa de endereços IP e a máscara de rede no servidor DHCP: 

Nas minhas configurações, defini a faixa de endereços IP de 10 a 254. Em seguida, configurei a máscara de rede com tamanho /24, o que equivale à submáscara 255.255.255.0.

![Captura de tela de 2024-06-16 15-24-18](https://github.com/Mareanx/windows-server-/assets/104228036/4f357240-d04d-4907-b152-858ac88fb21a)

Nesta parte, você configura uma faixa de IPs que deseja excluir. Essa configuração é útil se precisar excluir uma faixa específica que esteja dentro da faixa definida anteriormente. No entanto, como não é o nosso caso, podemos avançar para a próxima configuração.

![Captura de tela de 2024-06-16 15-27-38](https://github.com/Mareanx/windows-server-/assets/104228036/cbaba048-33cd-4db0-83b5-5314303cd68a)

O tempo de locação de IP é um aspecto crucial do DHCP, determinando por quanto tempo um dispositivo pode utilizar o mesmo endereço IP atribuído antes de renovar a solicitação. Esta configuração é fundamental para evitar a escassez de endereços IP em ambientes com alta rotatividade de dispositivos, como shoppings e redes empresariais dinâmicas.

##### **Importância do Tempo de Locação de IP**

> **Gerenciamento de Endereços IP:** Ajuda a gerenciar eficientemente a disponibilidade de endereços IP na rede, evitando esgotamento prematuro.

> **Prevenção de Problemas de Conexão:** Configurar um tempo adequado de locação de IP evita problemas como falhas na obtenção de endereço IP ("Não foi possível obter endereço IP").

> **Ambientes Dinâmicos:** Em ambientes com muitos dispositivos móveis ou que frequentemente conectam e desconectam da rede, um tempo de locação mais curto pode ser preferível para liberar endereços IP rapidamente.

No nosso caso, configurei o tempo de 1 dia para renovar os IPs das máquinas. Essa configuração é ajustada conforme as necessidades específicas do ambiente em que o servidor DHCP está operando, garantindo uma gestão eficiente dos endereços IP disponíveis.

![Captura de tela de 2024-06-16 15-31-47](https://github.com/Mareanx/windows-server-/assets/104228036/20de6046-aeaf-4f0f-8304-6fe3750d9081)

Agora é só prosseguir normalmente. 

![Captura de tela de 2024-06-16 15-33-05](https://github.com/Mareanx/windows-server-/assets/104228036/1b4e7c36-162c-4f6e-9b58-b81330a75620)

Nesta etapa, configuramos o gateway que as máquinas na rede receberão para direcionar o tráfego para fora da rede local. No meu caso, configurei o gateway para ser o próprio servidor DHCP.

Esta configuração direciona todo o tráfego de rede das máquinas para o servidor DHCP como o gateway padrão. Isso pode ser útil em certos ambientes de rede, especialmente em configurações mais simples ou em redes menores onde o servidor DHCP também atua como roteador ou gateway para acessar outras redes ou a Internet.

![Captura de tela de 2024-06-16 15-34-53](https://github.com/Mareanx/windows-server-/assets/104228036/5f52a467-7840-40b3-8d43-f4db63cf87dc)


Nesta etapa, configuramos os servidores DNS que as máquinas na rede receberão para resolver nomes de domínio em endereços IP. No meu caso, configurei o servidor DNS principal como sendo o meu servidor e o servidor DNS secundário como 1.1.1.3.

Esta configuração garante que as máquinas conectadas à rede possam resolver nomes de domínio para endereços IP de forma eficiente, facilitando a navegação na internet e a comunicação com outros sistemas na rede.


![Captura de tela de 2024-06-16 15-38-21](https://github.com/Mareanx/windows-server-/assets/104228036/bcd8e120-a839-4966-831f-ebac8fe29703)

Agora é só prosseguir

![Captura de tela de 2024-06-16 15-39-43](https://github.com/Mareanx/windows-server-/assets/104228036/999688b9-9d4e-4b6e-b823-8bf750c16510)


![Captura de tela de 2024-06-16 15-39-48](https://github.com/Mareanx/windows-server-/assets/104228036/c748afa6-23b5-4943-982d-62f13cea49e7)

Agora podemos ver nossa configuração

![Captura de tela de 2024-06-16 15-41-16](https://github.com/Mareanx/windows-server-/assets/104228036/e3653502-4a29-4fce-b80a-83462445b128)


Agora vamos acessar nossa configuração onde encontraremos a pasta de Reservas. Ao clicar com o botão esquerdo do mouse, selecione "New Reservation". Isso nos permitirá criar IPs reservados para máquinas específicas.


![Captura de tela de 2024-06-16 15-46-05](https://github.com/Mareanx/windows-server-/assets/104228036/8a7234de-6f04-4c45-b664-2b3c4ba007da)

![Captura de tela de 2024-06-16 15-46-11](https://github.com/Mareanx/windows-server-/assets/104228036/65aca237-48cc-4cce-b9cc-cabd10ad7183)

![Captura de tela de 2024-06-16 15-46-27](https://github.com/Mareanx/windows-server-/assets/104228036/5a29a1b0-ddb4-41fd-9919-4b279bd748fa)

![Captura de tela de 2024-06-16 15-47-10](https://github.com/Mareanx/windows-server-/assets/104228036/dc8daf49-3137-4180-8ca7-fe79c6087a12)

Clique com o botão direito do mouse em cima de IPV4 e selecione "Reconcile All Scopes", em seguida, clique em "Verify" para verificar se nossa configuração está correta. Como podemos ver, está tudo OK aqui.

![Captura de tela de 2024-06-16 16-10-47](https://github.com/Mareanx/windows-server-/assets/104228036/687fd553-adcc-471d-b839-f2b8aeacd3cc)


Clique com o botão esquerdo do mouse em cima de IPV4 e selecione "Properties". Ative a opção para atualizar as estatísticas e defina para atualizar a cada 8 horas.

![Captura de tela de 2024-06-16 16-12-29](https://github.com/Mareanx/windows-server-/assets/104228036/0d3152c0-f512-4583-9aca-ef46157a66c4)

![image](https://github.com/Mareanx/windows-server-/assets/104228036/ea8aaeee-da71-4910-9d8d-20ea928c7bf1)

Agora clique com o botão esquerdo do mouse em cima de IPV4 e selecione "Display Statistics" para visualizar as estatísticas do nosso DHCP.


![Captura de tela de 2024-06-16 16-14-32](https://github.com/Mareanx/windows-server-/assets/104228036/e1365960-592f-49f2-b9aa-14668dec20b0)


![Captura de tela de 2024-06-16 16-15-43](https://github.com/Mareanx/windows-server-/assets/104228036/8a0d46b4-b23f-4fbf-81ae-a216287fd183)


***

## 12. Servidor de Impressão

Um servidor de impressão é um dispositivo ou software que gerencia impressoras e processos de impressão em uma rede de computadores. Ele desempenha um papel crucial ao facilitar o compartilhamento de impressoras entre vários usuários, oferecendo uma maneira centralizada de controlar e monitorar tarefas de impressão. Além disso, um servidor de impressão pode fornecer recursos adicionais, como filas de impressão para gerenciar múltiplos trabalhos de impressão, controle de acesso para proteger documentos confidenciais e suporte a diferentes tipos de impressoras e protocolos de rede.

**Funções Principais de um Servidor de Impressão:**

> **Compartilhamento de Impressoras:** Permite que várias máquinas na rede acessem uma ou mais impressoras compartilhadas, reduzindo a necessidade de comprar e manter várias impressoras individuais.

> **Gerenciamento Centralizado:** Facilita o gerenciamento de todas as impressoras conectadas à rede a partir de um local central, o que inclui monitoramento de status, configuração de parâmetros e atualizações de firmware.

> **Fila de Impressão:** Organiza os trabalhos de impressão em uma fila, priorizando e distribuindo-os para as impressoras conforme necessário, garantindo um fluxo eficiente de trabalho.

> **Segurança de Impressão:** Implementa medidas de segurança, como autenticação de usuário e criptografia de dados, para proteger documentos sensíveis durante o processo de impressão.

> **Monitoramento e Relatórios:** Fornece ferramentas para monitorar o uso da impressora, gerar relatórios de atividades e diagnosticar problemas, melhorando a eficiência operacional e reduzindo custos.

Um servidor de impressão é essencial em ambientes corporativos e educacionais onde várias pessoas precisam acessar recursos de impressão de forma simultânea e segura. Ele simplifica a gestão de recursos de impressão, promovendo um ambiente de trabalho mais eficiente e produtivo.

### Instalação 

Passos para Instalação do Servidor de Impressão no Windows Server:

* Abra o Gerenciador do Servidor no Windows Server.
* Clique em Adicionar funções e recursos.
* Avance até a tela de seleção de funções e marque a caixa de seleção Servidor de Impressão.
* Continue com a instalação, seguindo as instruções padrão.

Assim como mostrado nos passoas abaixo: 

1° passo: 

![Captura de tela de 2024-06-16 18-34-08](https://github.com/Mareanx/windows-server-/assets/104228036/4229113d-8851-4b08-b328-c6d32809f0d6)



2° passo: 

![Captura de tela de 2024-06-16 18-34-16](https://github.com/Mareanx/windows-server-/assets/104228036/f9fc0ad4-a596-4aa0-bdea-bde1775076f5)




3° passo:

![Captura de tela de 2024-06-16 18-34-37](https://github.com/Mareanx/windows-server-/assets/104228036/40a98202-9596-42e1-a118-4659e4554739)



4° passo:

![Captura de tela de 2024-06-16 18-35-21](https://github.com/Mareanx/windows-server-/assets/104228036/0ff78c84-c4fa-491a-95ad-8728a199c887)


5° passo:

![Captura de tela de 2024-06-16 18-35-27](https://github.com/Mareanx/windows-server-/assets/104228036/8c1a9ebd-33a4-4368-a932-acdb06be9494)


6° passo (selecione o Internet Printing):

![Captura de tela de 2024-06-16 18-35-55](https://github.com/Mareanx/windows-server-/assets/104228036/c1afbd5b-78ff-48b4-8c40-70439393cb95)


7° passo: 

![Captura de tela de 2024-06-16 18-36-08](https://github.com/Mareanx/windows-server-/assets/104228036/2c1932d8-2020-4859-8871-b1c82d928dbf)



8° passo: 

![Captura de tela de 2024-06-16 18-36-40](https://github.com/Mareanx/windows-server-/assets/104228036/54d77ef7-b497-4516-be55-23c3ed081486)



9° passo: 

![Captura de tela de 2024-06-16 18-36-50](https://github.com/Mareanx/windows-server-/assets/104228036/8a59753d-c328-44e3-be60-379245ea58e5)



10° passo:

![Captura de tela de 2024-06-16 18-38-51](https://github.com/Mareanx/windows-server-/assets/104228036/e2e7c468-7c9f-499c-b583-3f4ea37e4e09)


### Configuração do Servidor de Impressão 

Para configurar e gerenciar a função de servidor de impressão no Windows Server, vá em Tools e em seguida vá até Print Management (Gerenciamento de Impressão). Desta forma: 


![Captura de tela de 2024-06-16 19-03-02](https://github.com/Mareanx/windows-server-/assets/104228036/cbd48dfd-d221-4079-b8fe-0d0cef740578)


![Captura de tela de 2024-06-16 19-03-14](https://github.com/Mareanx/windows-server-/assets/104228036/4b98444f-56f0-42e2-9775-d254b7d00520)


![Captura de tela de 2024-06-16 19-03-57](https://github.com/Mareanx/windows-server-/assets/104228036/431a5bfe-b861-47c5-b100-2902774d2e94)

Em um ambiente de Print Server, que é um servidor dedicado ao gerenciamento de impressoras em uma rede, existem várias pastas e configurações importantes:

* **Drivers:** Esta pasta contém os drivers de impressora necessários para cada modelo de impressora suportado pelo servidor. Os drivers são essenciais para permitir que os dispositivos cliente se comuniquem corretamente com as impressoras, garantindo uma impressão eficiente e compatível: 

![Captura de tela de 2024-06-16 19-09-08](https://github.com/Mareanx/windows-server-/assets/104228036/60b461c9-0184-40b7-81c7-012652829cbc)


* **Forms:** Aqui são armazenadas todas as configurações de formas de papel disponíveis para impressão. Isso inclui tamanhos padrões de papel, como A4, Carta, Legal, bem como configurações personalizadas para requisitos específicos de impressão.


![Captura de tela de 2024-06-16 19-10-30](https://github.com/Mareanx/windows-server-/assets/104228036/51999fb1-ff98-4783-ae7d-4176227b513f)


* **Ports:** Esta pasta mantém o registro de todas as portas de comunicação configuradas para cada impressora no servidor. Isso abrange portas físicas (como USB, Ethernet) e portas lógicas configuradas para gerenciar a comunicação e o acesso às impressoras.


![Captura de tela de 2024-06-16 19-10-58](https://github.com/Mareanx/windows-server-/assets/104228036/47c8bb25-17c7-4fef-a6a5-2b4b89e9d90d)


* **Printers:** Nesta seção são listadas todas as impressoras configuradas no servidor. Cada entrada corresponde a uma impressora física ou virtual, onde são ajustadas configurações específicas, como compartilhamento, permissões de acesso, filas de impressão e configurações de segurança.: 

![Captura de tela de 2024-06-16 19-12-34](https://github.com/Mareanx/windows-server-/assets/104228036/0e2621cc-d8b8-4b89-a91c-d4d522ab863f)


Essas pastas e configurações são fundamentais para o funcionamento eficiente e para a administração centralizada das impressoras dentro de um ambiente de rede. Elas permitem que os administradores gerenciem facilmente os drivers, formas de papel, portas e impressoras, garantindo que as operações de impressão sejam suaves e sem problemas para todos os usuários da rede.

Agora iremos adicionar uma porta padrão para as impressoras. Para isso vamos seguir os seguintes passos: 

* No Print Management, localize o nome do servidor de impressão na barra lateral esquerda, abaixo de "Servidores de Impressão".

* Clique com o botão esquerdo no nome do servidor de impressão e selecione Propriedades.

![Captura de tela de 2024-06-16 19-18-16](https://github.com/Mareanx/windows-server-/assets/104228036/da6c7199-a2eb-4c75-ab0d-bb44efc3b100)

* Na janela de propriedades do servidor de impressão, vá para a guia Portas.

* Aqui você verá uma lista de todas as portas de impressora atualmente configuradas no servidor.

![Captura de tela de 2024-06-16 19-18-47](https://github.com/Mareanx/windows-server-/assets/104228036/3b35acd3-d954-4776-8f9d-e047ec98531c)

* Para adicionar uma nova porta padrão, clique em Adicionar Porta... ou Adicionar Porta Padrão... (dependendo da versão do Windows Server).

* Siga o assistente para adicionar a porta. Você pode escolher uma porta física (como uma porta USB ou Ethernet) ou uma porta lógica configurada para gerenciar a comunicação com as impressoras.

![Captura de tela de 2024-06-16 19-20-44](https://github.com/Mareanx/windows-server-/assets/104228036/a7140e5a-bdfb-4582-bf50-484ba0e97625)

* Selecione a opção Standard TCP/IP e depois em New Port

![Captura de tela de 2024-06-16 19-20-48](https://github.com/Mareanx/windows-server-/assets/104228036/08fb30e5-66d7-413a-98e2-5cf1fe9bd2b3)

![Captura de tela de 2024-06-16 19-22-10](https://github.com/Mareanx/windows-server-/assets/104228036/0a3e3dff-fffa-4e8d-9d04-4b567306921c)

Agora vamos colocar o IP da impressora e a porta.

![Captura de tela de 2024-06-16 19-23-30](https://github.com/Mareanx/windows-server-/assets/104228036/24bde99e-50b5-4aba-931a-41d2e199baf2)

![Captura de tela de 2024-06-16 19-23-46](https://github.com/Mareanx/windows-server-/assets/104228036/f31aa4a4-04ac-46d4-8035-7d9e4fe41160)

Depois aperte em "Next": 

![Captura de tela de 2024-06-16 19-23-51](https://github.com/Mareanx/windows-server-/assets/104228036/6cfc9219-83ba-4664-bf75-1e60e3ddae42)

"Next" novamente: 

![Captura de tela de 2024-06-16 19-25-00](https://github.com/Mareanx/windows-server-/assets/104228036/88ee36a7-bbae-4049-a2ac-e0937bfa09de)

Agora finalize em "finish": 

![Captura de tela de 2024-06-16 19-26-01](https://github.com/Mareanx/windows-server-/assets/104228036/66e69b66-ef28-4de6-b8e2-ce444c3bb428)

Pronto, agora é possível ver a porta que acabamos de adicionar: 

![Captura de tela de 2024-06-16 19-27-24](https://github.com/Mareanx/windows-server-/assets/104228036/d27cbcea-5871-449b-8d16-8fb311baceec)

A próxima configuração a ser feita, vai ser a adição de um drive para nossa impressora, para isso vá em Drivers e depois em Add: 


![Captura de tela de 2024-06-16 19-31-38](https://github.com/Mareanx/windows-server-/assets/104228036/436acc71-1028-41f8-bba6-208da7978057)


![Captura de tela de 2024-06-16 19-31-42](https://github.com/Mareanx/windows-server-/assets/104228036/70fd517e-d6c0-4ede-9542-3cf0cf01ffcd)

Clique em "Next": 

![Captura de tela de 2024-06-16 19-31-42](https://github.com/Mareanx/windows-server-/assets/104228036/6981b1c1-7a94-421b-9b28-fe4bb8202fdd)

No meu caso eu selecionei a opção de x64: 

![Captura de tela de 2024-06-16 19-33-57](https://github.com/Mareanx/windows-server-/assets/104228036/b1a6a63b-6373-4bad-84fd-1953340cfffd)

Vá em "Next" novamente: 

![Captura de tela de 2024-06-16 19-35-55](https://github.com/Mareanx/windows-server-/assets/104228036/751bc9cb-956a-4f79-b44d-ec070a2bd8bc)

No Print Management, você pode selecionar e instalar drivers de impressora diretamente do servidor, que já possui uma variedade de drivers disponíveis. Escolhi um dos drivers pré-existentes para instalação. Vá em "Next" 

![Captura de tela de 2024-06-16 19-37-08](https://github.com/Mareanx/windows-server-/assets/104228036/3a6e4c63-a566-4f9e-8cc0-6d97b4914b4d)

e agora em "Finish", com isso podemos ver o drive que acabamos de instalar: 

![Captura de tela de 2024-06-16 19-37-15](https://github.com/Mareanx/windows-server-/assets/104228036/b7e252e5-60ef-485d-b368-220a01446421)

Seguindo a página web **127.0.0.1/printers/**, podemos ver que a função está funcionando corretamente, porém não temos nenhuma impressora, logo está vazio: 

![Captura de tela de 2024-06-16 19-44-38](https://github.com/Mareanx/windows-server-/assets/104228036/24ac7849-120c-4ee8-9cd0-db1fc50a37e9)

Vamos adicionar uma impressora: clique com o botão direito em "Printers" e depois em "Add Printer".


![Captura de tela de 2024-06-16 19-47-00](https://github.com/Mareanx/windows-server-/assets/104228036/9445907d-8df3-44d0-b652-ad86a5d0edc6)


Selecione a segunda opção para adicionar uma impressora usando uma porta existente

![Captura de tela de 2024-06-16 19-47-46](https://github.com/Mareanx/windows-server-/assets/104228036/c2800280-71a5-442d-8c70-7ba1b70e2a97)

Agora clique em Install a New Driver para instalar um novo drive para nossa impressora. 


![Captura de tela de 2024-06-16 19-49-41](https://github.com/Mareanx/windows-server-/assets/104228036/387c3404-39e4-45c8-a542-72888733ae7e)

Vá em "Next"

![Captura de tela de 2024-06-16 19-50-25](https://github.com/Mareanx/windows-server-/assets/104228036/a558d8d7-db93-484e-9863-f6c64389ff34)

Vá em "Next" novamente até chegar na tela final: 

![Captura de tela de 2024-06-16 19-50-32](https://github.com/Mareanx/windows-server-/assets/104228036/f95b2790-ccad-4471-9516-2a8aa0286431)


![Captura de tela de 2024-06-16 19-50-37](https://github.com/Mareanx/windows-server-/assets/104228036/5a2508e3-6fd9-4c25-9603-62eaf9c225bd)

Agora vá em "Finish": 

![Captura de tela de 2024-06-16 19-50-44](https://github.com/Mareanx/windows-server-/assets/104228036/cb54fd80-a878-49d2-9682-b9f1d9eaf959)

Atualize  a página web **127.0.0.1/printers/** e você verá nossa nova impressora adicionada lá: 

![Captura de tela de 2024-06-16 19-51-32](https://github.com/Mareanx/windows-server-/assets/104228036/c0b9c9c3-9c7a-466a-8d5f-45f1c99593f7)

## 13. Active Directory: Serviço de Diretório Centralizado da Microsoft para Redes Corporativas

O Active Directory (AD) é um serviço de diretório desenvolvido pela Microsoft, fundamental para a gestão de recursos de rede em ambientes corporativos que utilizam sistemas operacionais Windows Server. Abaixo estão os principais aspectos do Active Directory:

> **Serviço de Diretório:** O AD funciona como um repositório centralizado para armazenar informações e configurações de rede, incluindo usuários, computadores, grupos de segurança, políticas de grupo e outros objetos.

> **Organização Hierárquica:** Os recursos são organizados em unidades lógicas chamadas de domínios. Múltiplos domínios podem ser agrupados em uma estrutura hierárquica conhecida como árvore de domínio.

> **Autenticação e Autorização:** O AD gerencia autenticação e autorização de usuários e computadores na rede, garantindo que apenas usuários autorizados tenham acesso aos recursos específicos com base em suas permissões.

> **Políticas de Grupo:** Utiliza Políticas de Grupo para definir configurações de segurança, configurações de desktop e outras configurações para usuários e computadores dentro da rede, garantindo consistência e conformidade.

> **Integração com Serviços Microsoft:** Integra-se de forma nativa com outros serviços da Microsoft, como Exchange Server para e-mail, SharePoint para colaboração e outros, facilitando a administração e o uso integrado desses serviços.

> **Replicação e Tolerância a Falhas:** O AD suporta replicação de dados entre múltiplos controladores de domínio para assegurar disponibilidade contínua e resistência a falhas na rede.

> **Segurança Avançada:** Oferece recursos robustos de segurança, incluindo controle granular de acesso, criptografia de dados, políticas de senha e auditoria, garantindo a proteção dos dados e recursos da organização.

> **Escalabilidade e Desempenho:** Projetado para suportar redes de grande porte, o AD é altamente escalável e otimizado para oferecer desempenho eficiente mesmo em ambientes com muitos usuários e recursos.

O Active Directory desempenha um papel crucial na administração de redes corporativas baseadas em tecnologias Microsoft, proporcionando uma infraestrutura centralizada e segura para gerenciamento de identidade, acesso e recursos de rede.

### Instalando

1° passo: 

![Captura de tela de 2024-06-16 20-45-49](https://github.com/Mareanx/windows-server-/assets/104228036/311b8ee5-5b91-482f-a1fb-4d8aa2b6c244)

2° passo: 

![Captura de tela de 2024-06-16 20-45-58](https://github.com/Mareanx/windows-server-/assets/104228036/0c867b25-c73f-4856-9247-c47c6451f549)

3° passo: 

![Captura de tela de 2024-06-16 20-47-32](https://github.com/Mareanx/windows-server-/assets/104228036/28630de8-7d93-4ee4-b544-0b0ad40269c7)

4° passo: 

![Captura de tela de 2024-06-16 20-47-43](https://github.com/Mareanx/windows-server-/assets/104228036/817d0911-c314-4b30-bc18-179f8835c499)

5° passo: 

![Uploading Captura de tela de 2024-06-16 20-47-50.png…]()

6° passo: 

![Captura de tela de 2024-06-16 20-48-20](https://github.com/Mareanx/windows-server-/assets/104228036/eb72e4f7-32b6-4ecf-8dba-6268d92f08f8)

7° passo (clique em Promote this server to a domain controller) : 

![Captura de tela de 2024-06-16 20-48-20](https://github.com/Mareanx/windows-server-/assets/104228036/40d16574-adb4-4a22-b71d-fe849515da06)

8° passo: 

**como domínio eu coloquei IFMA.MARIANA**

![Captura de tela de 2024-06-16 20-48-25](https://github.com/Mareanx/windows-server-/assets/104228036/7a0febf2-aa52-408d-8985-e5161fcae258)


![Captura de tela de 2024-06-16 20-48-58](https://github.com/Mareanx/windows-server-/assets/104228036/c6677f55-e5e5-41f0-8f49-a2f2033b6ece)


9° passo (clique em "Next"), na próxima tela devemos colocar nossa senha:


![Captura de tela de 2024-06-16 20-49-45](https://github.com/Mareanx/windows-server-/assets/104228036/27fb8629-34c5-49df-8a24-55c3c251a607)


![Captura de tela de 2024-06-16 20-50-12](https://github.com/Mareanx/windows-server-/assets/104228036/79126941-c016-4209-89bb-4cb4132d4f2f)

Prossiga: 

![Captura de tela de 2024-06-16 20-58-51](https://github.com/Mareanx/windows-server-/assets/104228036/5aacbf4c-7358-4e8f-83f6-0541e55d835a)

Agora clique em next até chegar em NetBios: 


![Captura de tela de 2024-06-16 20-58-51](https://github.com/Mareanx/windows-server-/assets/104228036/108efbe2-05b1-4b87-82da-a8862b749ee2)


Coloque o nome desejado no NetBIOS: 

![Captura de tela de 2024-06-16 20-59-13](https://github.com/Mareanx/windows-server-/assets/104228036/3cdc2dbb-a9ea-4991-80ef-781246c1f2ee)

Aperte em "Next"

![Captura de tela de 2024-06-16 21-02-26](https://github.com/Mareanx/windows-server-/assets/104228036/1b3956ff-22ec-4110-b245-6be9dc822407)

Aperte "Next", em Review Options irá mostrar um resumo das configurações feitas

![Captura de tela de 2024-06-16 21-03-10](https://github.com/Mareanx/windows-server-/assets/104228036/ed13fcdf-5a24-4b00-91cc-277e7a10cc4e)

Aperte em "Next" novamente, em Prerequisites Check irá mostrar as atualizações que precisam ser feitas, os avisos com o simbolo de atenção são normais, caso você encontre algum aviso em vermelho é porque existe algum problema para ser resolvido em seu servidor


![Captura de tela de 2024-06-16 21-07-55](https://github.com/Mareanx/windows-server-/assets/104228036/2d5c16c8-34c6-42e8-91fb-043def046f96)


Clique em "Install" para concluir e espere sua máquina reiniciar: 

![Captura de tela de 2024-06-16 21-09-11](https://github.com/Mareanx/windows-server-/assets/104228036/dccaa00a-0d56-48b7-83df-28392ad886e9)


![Captura de tela de 2024-06-16 21-10-39](https://github.com/Mareanx/windows-server-/assets/104228036/18cbef80-f5e9-4563-8e8e-6855cbf88963)


![Captura de tela de 2024-06-16 21-10-48](https://github.com/Mareanx/windows-server-/assets/104228036/2c5336fe-a050-467f-bc47-0085ec42a994)


![Captura de tela de 2024-06-16 21-11-06](https://github.com/Mareanx/windows-server-/assets/104228036/77732d86-e865-41a7-a49a-08787ce9f36b)


![Captura de tela de 2024-06-16 21-17-45](https://github.com/Mareanx/windows-server-/assets/104228036/473189da-d666-47f1-bac6-67278011c16c)

Agora é possível notar que a tela inicial mudou 

![Captura de tela de 2024-06-16 21-18-11](https://github.com/Mareanx/windows-server-/assets/104228036/e02cbf1b-bf3b-4062-92f0-46b9b8f83545)

### Configurando do Active Directory 

Primeiramente vamos em "Tools" e em seguida em "DNS":

![Captura de tela de 2024-06-16 21-24-36](https://github.com/Mareanx/windows-server-/assets/104228036/02e60f3d-0743-40a2-99d4-524e00ccc9df)

Ao clicar em DNS você irá para uma tela que mostrará todas as configurações pré-definidas: 

![Captura de tela de 2024-06-16 21-25-13](https://github.com/Mareanx/windows-server-/assets/104228036/74e7a459-883c-447e-b26d-5b6f2fbb208f)

Para criar uma nova configuração de DNS no Active Directory, você pode seguir estes passos simples:

**Acesso ao Gerenciador de DNS:**
> Abra o "Gerenciador de DNS" no servidor Windows onde o Active Directory está configurado.

**Localização do Domínio:**
> Navegue até o domínio desejado no painel esquerdo do Gerenciador de DNS.

**Criação de Novo Registro:**
> Clique com o botão direito do mouse no nome do domínio específico.

**Selecione uma das opções disponíveis no menu contextual, como:**

> New Host (A or AAAA): Para criar um novo registro de host IPv4 ou IPv6:

![Captura de tela de 2024-06-16 21-32-04](https://github.com/Mareanx/windows-server-/assets/104228036/a231f672-3679-44a0-a798-511765547e95)

![Captura de tela de 2024-06-16 21-30-23](https://github.com/Mareanx/windows-server-/assets/104228036/b8144b0e-2720-4398-aea6-01fae556d3c2)


> New Alias (CNAME): Para configurar um novo registro de alias, que permite múltiplos nomes para o mesmo host.
Essas opções permitem que você configure novos registros de DNS conforme necessário para gerenciar e acessar recursos dentro da rede corporativa. Certifique-se de fornecer os detalhes corretos para cada novo registro criado no seu domínio do Active Directory.:

![Captura de tela de 2024-06-16 21-34-18](https://github.com/Mareanx/windows-server-/assets/104228036/52aaed01-9a08-4191-bd8f-d54396dce395)


![Captura de tela de 2024-06-16 21-30-37](https://github.com/Mareanx/windows-server-/assets/104228036/77239662-efce-4d1c-bb8f-ea26e6a9acea)

Agora vamos em "tools" novamente e em seguida vamos até Active Directory Users and Computers


![Captura de tela de 2024-06-16 21-38-46](https://github.com/Mareanx/windows-server-/assets/104228036/b14d23d2-82a4-4ac2-aea7-ac1cae075fae)

![image](https://github.com/Mareanx/windows-server-/assets/104228036/b4a7786a-7e74-47be-9a81-a7d229fbb131)

Nessa janela do Active Directory, é onde configuramos todas as políticas de grupo do Windows. Na pasta "Users", encontramos vários usuários listados, porém não é aconselhável criar novos usuários diretamente nessa pasta para evitar desorganização.

![image](https://github.com/Mareanx/windows-server-/assets/104228036/c9eae1b6-62e9-4844-8300-779896c009c4)

Para resolver isso, vamos clicar com o botão direito do mouse em cima de "IFMA.MARIANA" e em seguida selecionar "New" e depois "Organizational Unit" para criar uma unidade organizacional. Isso nos permite estruturar a organização de forma mais eficiente, como separar diferentes setores ou departamentos da empresa.

![Captura de tela de 2024-06-16 21-41-33](https://github.com/Mareanx/windows-server-/assets/104228036/86ef42e2-3533-4f4d-b67a-9143bc564594)


![Captura de tela de 2024-06-16 21-41-53](https://github.com/Mareanx/windows-server-/assets/104228036/f41973b1-cb71-4d93-bd83-921209611b4a)

Após clicar com o botão direito do mouse em "IFMA.MARIANA" e selecionar "New" e depois "Organizational Unit", criei uma unidade organizacional chamada "Alunos" para separar todos os alunos, como em uma escola. Também criei uma unidade para os professores, facilitando a organização e o gerenciamento dos diferentes grupos dentro da estrutura do Active Directory.


![Captura de tela de 2024-06-16 21-42-44](https://github.com/Mareanx/windows-server-/assets/104228036/ba771b3f-14a5-42a4-a1b9-002f4a3951e7)

![image](https://github.com/Mareanx/windows-server-/assets/104228036/4abea831-4b6e-4080-a0b5-056906e08db9)

![image](https://github.com/Mareanx/windows-server-/assets/104228036/b844d17c-9b84-4d4a-9d29-215d590d305e)

Agora, ao clicar com o botão direito do mouse na unidade dos professores e selecionar "New" e depois "User", vamos proceder com a criação de um novo usuário no Active Directory.

![image](https://github.com/Mareanx/windows-server-/assets/104228036/b1f0781f-ba4a-452e-94ba-c4380af3ce07)

Nessa tela, o processo é direto: você insere o nome e sobrenome do usuário, seguido pelo nome de login único. Se houver duplicidade de nomes, estratégias como inverter o nome e sobrenome ou usar um segundo sobrenome são recomendadas para contornar essa questão.

![image](https://github.com/Mareanx/windows-server-/assets/104228036/4a7fae72-1aea-4e43-956b-f4524bb8a102)

Nesta tela, você define a senha inicial para o usuário. Essa senha inicial deve ser padrão para todos os novos usuários, pois vamos marcar a opção "User must change password at next logon", que obriga o usuário a trocar a senha no próximo login. Isso é crucial para garantir a segurança da empresa. Além disso, cada usuário é responsável por sua própria conta, pois todas as ações serão registradas em seu 


![Captura de tela de 2024-06-16 21-48-38](https://github.com/Mareanx/windows-server-/assets/104228036/90d7d861-798b-4585-b295-144b5f3f3e79)

Agora é só finalizar no finish

![Captura de tela de 2024-06-16 21-50-03](https://github.com/Mareanx/windows-server-/assets/104228036/3044dd31-0855-4100-b4fa-9d7fde2954e1)

![image](https://github.com/Mareanx/windows-server-/assets/104228036/2218c2f0-0e1c-49d9-a363-acb952060584)

Após criar o usuário, você pode clicar com o botão direito sobre ele e selecionar "Properties".

![image](https://github.com/Mareanx/windows-server-/assets/104228036/a8c9a267-ba9b-41a2-9121-0ee4d6786e1b)

Ao acessar as propriedades do usuário no Active Directory, você encontrará diversas guias que detalham informações essenciais:

* **Account:** Inclui detalhes como nome de usuário, senha, status da conta (ativa ou desativada) e opções de bloqueio de conta.

* **General:** Oferece informações gerais como nome completo, descrição, e foto do usuário.

* **Address:** Contém detalhes de endereço, como rua, cidade, estado, CEP, país e outras informações de contato.

* **Telephones:** Inclui números de telefone como residencial, comercial, celular e fax.

* **Organization:** Fornece informações sobre a organização do usuário, como nome da empresa, departamento, cargo e gerente.

* **Account:** Configurações adicionais da conta, como a exigência de alteração de senha no próximo logon, senha que nunca expira, e permissões para alterar a própria senha.

* **Profile:** Inclui configurações de perfil do usuário, como pasta inicial, caminho do script de logon, unidade de mapeamento, e configurações de diretiva de grupo.

* **Member Of:** Mostra os grupos dos quais o usuário é membro, facilitando a gestão de permissões e acessos.

Essas guias fornecem um conjunto abrangente de informações e configurações para administrar de forma eficiente as contas de usuário no ambiente do Active Directory.

![image](https://github.com/Mareanx/windows-server-/assets/104228036/bcbd7c68-cc19-4172-a5d7-31219fe52e1c)

Em "Member Of", é onde configuramos as permissões do usuário no Active Directory. Por exemplo, se criamos um novo usuário para ser o administrador do servidor, podemos atribuir permissões adicionando-o aos grupos apropriados.

![image](https://github.com/Mareanx/windows-server-/assets/104228036/7337efa0-1119-42f0-84f6-65e2bf4a76f9)

![image](https://github.com/Mareanx/windows-server-/assets/104228036/01ed931c-b180-4075-869f-014ce76d0c8c)

Depois, clique em "Find Now" para listar todos os tipos de usuários disponíveis. Em seguida, você pode selecionar quais permissões deseja atribuir a esse usuário, adicionando-o aos grupos relevantes no Active Directory.

![Captura de tela de 2024-06-16 21-56-59](https://github.com/Mareanx/windows-server-/assets/104228036/841973f5-85f0-4a1a-9814-fc202808ea71)

No meu caso, escolhi estas permissões porque este usuário será o administrador.
![image](https://github.com/Mareanx/windows-server-/assets/104228036/39d6ba08-c0cc-4081-944d-aa97003f875c)

![image](https://github.com/Mareanx/windows-server-/assets/104228036/cf7dd343-34f9-4d88-b40f-28b68a9e6583)

![Captura de tela de 2024-06-16 22-00-26](https://github.com/Mareanx/windows-server-/assets/104228036/55925caa-a296-45ee-b6f6-04304dfedf22)


Agora, vá em "Tools" e depois em "Group Policy Management" para configurar as políticas de grupo no Active Directory.

![Captura de tela de 2024-06-16 22-03-50](https://github.com/Mareanx/windows-server-/assets/104228036/6fa5a415-cec3-47d6-9fc5-47f4e0ecb4ee)

![Captura de tela de 2024-06-16 22-03-58](https://github.com/Mareanx/windows-server-/assets/104228036/4d404ea9-361a-40eb-95aa-1676f6b9c0d5)

![image](https://github.com/Mareanx/windows-server-/assets/104228036/ab0b8f91-6bfb-4b99-8fdf-4241fd65b672)

Em "Domains" > "IFMA.MARIANA" > "Default Domain Policy", clique com o botão direito do mouse e selecione "Edit" para editar as configurações padrão do seu domínio no Editor de Políticas de Grupo (Group Policy Management Editor).

![image](https://github.com/Mareanx/windows-server-/assets/104228036/1854fd9a-2406-48a1-a5db-08cfac0e5cab)

Aqui no Editor de Políticas de Grupo (Group Policy Management Editor), temos duas categorias principais: "Computer Configuration" e "User Configuration". As configurações em "Computer Configuration" são aplicadas às máquinas em si, independentemente do usuário que fizer login. Já as configurações em "User Configuration" são aplicadas ao usuário, permitindo personalizações individuais, mesmo que diferentes usuários usem o mesmo computador.

Existem diversas configurações disponíveis, desde restringir o acesso a programas específicos até criar configurações altamente personalizadas para usuários ou grupos de usuários. Vou destacar algumas configurações que você pode configurar aqui:

> Restrições de Programas: Permitir ou bloquear o uso de determinados programas.

> Configurações de Segurança: Definir políticas de senha, restrições de conta, e configurações de segurança do sistema.

> Configurações de Rede: Definir configurações de proxy, mapeamento de unidades de rede, e políticas de firewall.

> Configurações de Desktop: Definir papéis de parede, ícones e outras configurações visuais.

> Scripts de Logon e Logoff: Executar scripts específicos durante o logon ou logoff do usuário.

> Redirecionamento de Pastas: Redirecionar pastas do perfil do usuário para localizações específicas na rede.

Essas são apenas algumas das configurações que você pode personalizar aqui no Editor de Políticas de Grupo para gerenciar e controlar o ambiente de rede de forma eficiente e segura.

![image](https://github.com/Mareanx/windows-server-/assets/104228036/6a7a250a-459e-4454-8ba7-41e8ac22cdca)

Em "Computer Configuration" > "Windows Settings" > "Security Settings" > "Account Policies" > "Password Policy", encontramos várias configurações para controlar políticas de senha:

> Enforce password history: Determina o número de senhas anteriores que devem ser lembradas e impede que os usuários escolham uma senha que já foi usada recentemente.

> Maximum password age: Define a duração máxima de uma senha antes que o sistema exija que o usuário a altere.

> Minimum password age: Define a duração mínima que uma senha deve ser mantida antes que o usuário possa alterá-la novamente.

> Minimum password length: Especifica o número mínimo de caracteres necessários para uma senha.

> Password must meet complexity requirements: Exige que as senhas atendam a requisitos de complexidade, como a inclusão de letras maiúsculas, minúsculas, números e caracteres especiais.

> Store passwords using reversible encryption: Determina se as senhas são armazenadas usando criptografia reversível. É altamente recomendável deixar esta configuração desabilitada por questões de segurança, pois a criptografia reversível pode expor as senhas.

Essas configurações são essenciais para garantir a segurança das senhas dentro da rede, promovendo práticas de segurança robustas e alinhadas com as melhores práticas de gestão de identidade e acesso.

![image](https://github.com/Mareanx/windows-server-/assets/104228036/39cb024b-d4db-4b8d-858d-f62deceb6177)

Em "Password must meet complexity requirements", vamos desabilitar essa configuração. Isso significa que os usuários não precisarão mais criar senhas que atendam a requisitos de complexidade, como incluir letras maiúsculas, minúsculas, números e caracteres especiais. Com essa alteração, os usuários poderão escolher senhas que contenham apenas letras ou apenas números, simplificando o processo de criação de senha sem restrições adicionais de complexidade.


![Captura de tela de 2024-06-16 22-19-41](https://github.com/Mareanx/windows-server-/assets/104228036/b5f06876-14a6-44ca-8616-5bbc31fc7e6b)


![Captura de tela de 2024-06-16 22-20-08](https://github.com/Mareanx/windows-server-/assets/104228036/4f12e349-c451-4e01-a027-e85fb371509f)

Agora, em "Minimum password length" (Comprimento mínimo da senha), você pode configurar o número mínimo de caracteres que uma senha deve ter. Isso define a quantidade mínima de caracteres que os usuários devem incluir em suas senhas para garantir uma segurança básica.

![image](https://github.com/Mareanx/windows-server-/assets/104228036/b2b5fd06-7de2-459d-aef9-c3cb341cc89f)

Vou definir o tamanho mínimo da senha como 5 caracteres. É importante notar que esse valor não é recomendado para ambientes reais devido a questões de segurança, mas serve como exemplo para ilustrar como configurar essa política no Active Directory.

![Captura de tela de 2024-06-16 22-21-38](https://github.com/Mareanx/windows-server-/assets/104228036/53209a11-1799-4301-9931-8496ab0e7a78)

Após essa configuração básica, vamos criar uma política específica para o grupo de usuários Alunos. Para isso, clique com o botão direito do mouse sobre a pasta Alunos e selecione "Create a GPO in this domain, and Link it here". Essa ação criará uma nova Diretiva de Grupo (Group Policy Object - GPO) no domínio atual e a vinculará diretamente ao grupo de usuários Alunos.

![image](https://github.com/Mareanx/windows-server-/assets/104228036/587c1b90-da7d-4e3c-b0ef-dde9711d823c)

Vamos definir o nome da nossa configuração

![Captura de tela de 2024-06-16 22-25-46](https://github.com/Mareanx/windows-server-/assets/104228036/bf3896b4-6cb3-4d91-9831-ca6ccb17365f)

Pronto, agora clique com o botão direito do mouse sobre a configuração recém-criada para que possamos editá-la. Selecione "Edit" para abrir o Editor de Políticas de Grupo (Group Policy Management Editor).

![image](https://github.com/Mareanx/windows-server-/assets/104228036/9a894247-3b11-4d52-accc-d15751cafe82)

![image](https://github.com/Mareanx/windows-server-/assets/104228036/c5570199-38cd-4890-b976-f749b3799af0)

Indo em "Computer Configuration" > "Policies" > "Windows Settings" > "Security Settings" > "Local Policies" > "Security Options", encontramos diversas configurações, incluindo "Interactive Logon: Message text for users attempting to log on" (Logon interativo: Texto da mensagem para usuários que tentam fazer logon). Esta configuração permite que você defina uma mensagem personalizada que será exibida aos usuários quando eles tentarem fazer login no sistema.

![image](https://github.com/Mareanx/windows-server-/assets/104228036/4e389a84-c0ed-4350-92ba-124f48d3dcc2)

![image](https://github.com/Mareanx/windows-server-/assets/104228036/5a5eb526-bed7-49d5-adef-5674e1eae314)

Aqui podemos visualizar as configurações que foram criadas.

![Captura de tela de 2024-06-16 22-31-13](https://github.com/Mareanx/windows-server-/assets/104228036/d7c4860b-0088-4c1f-bad0-2456b5c3adbf)

## 14. Conclusão

A configuração e gestão eficaz dos serviços fundamentais no ambiente de rede são essenciais para garantir operações seguras e eficientes. Desde a implementação do Active Directory para controle de acesso e gerenciamento de políticas até a configuração de serviços como IIS para hospedagem web e DHCP para atribuição dinâmica de endereços IP, cada aspecto desempenha um papel crucial na estruturação da infraestrutura de TI de uma organização.

Ao compreender e aplicar corretamente esses serviços, as empresas podem otimizar o acesso a recursos, fortalecer a segurança da informação e facilitar a colaboração entre os usuários. A wiki oferece um guia abrangente para administradores de rede, proporcionando insights sobre configurações específicas, melhores práticas de implementação e a importância de cada serviço para o funcionamento harmonioso da rede corporativa.

Com isso, espera-se que os administradores de TI possam utilizar essas informações para maximizar a eficiência operacional, melhorar a segurança cibernética e oferecer um ambiente de trabalho digital confiável e produtivo para todos os usuários da organização.


















