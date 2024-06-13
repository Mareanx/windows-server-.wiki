<p align="center">
<img src="" alt="Alt Text">
</p>

## Introdução 

Bem-vindo à Wiki desenvolvida como parte do trabalho da disciplina de Redes II, oferecida no curso de Ciência da Computação do IFMA e ministrada pelo Professor Paulo Henrique. Esta plataforma foi cuidadosamente concebida com o propósito central de registrar minuciosamente todas as etapas da implementação do Windows Server. Seja você um iniciante curioso ou um entusiasta experiente, aqui encontrará um recurso abrangente e de fácil acesso para entender e dominar os meandros desse sistema operacional essencial em ambientes de rede.

Ao navegar por esta Wiki, você mergulhará em informações detalhadas e recursos essenciais, cuidadosamente selecionados para enriquecer sua compreensão sobre a configuração e administração do Windows Server. Desde a instalação inicial até a implementação avançada de serviços e políticas de rede, nosso objetivo é fornecer não apenas um guia prático, mas também uma visão aprofundada dos conceitos fundamentais que sustentam a infraestrutura de servidores Windows.


***

## Recursos utilizados:
* **Máquina Virtual (VM):** Utilizar uma plataforma de virtualização, como VMware Workstation, VirtualBox ou Hyper-V, para criar uma máquina virtual onde o Windows Server 2016 será instalado e configurado. A VM permite simular um ambiente de servidor sem a necessidade de hardware físico dedicado.
> **link para download da Máquina Virtual**: https://www.virtualbox.org/wiki/Downloads

* **ISO do Windows Server 2016:** Baixar a imagem de disco (ISO) do Windows Server 2016 a partir do site oficial da Microsoft ou de outras fontes confiáveis. Essa ISO será usada para instalar o sistema operacional na máquina virtual, seguindo os procedimentos adequados de instalação.

> **Link para download da ISO:** https://www.microsoft.com/pt-br/evalcenter/download-windows-server-2016


***
## Especificação do Computador: 
* 13ª geração Intel® Core™ i5-13450HX (10-core, cache de 20MB, até 4.6GHz)
* Memória RAM: 16GB DDR5 (2x8GB) 4800MT/s
* Placa de Vídeo: NVIDIA® GeForce® RTX™ 3050, 6GB GDDR6
* Armazenamento: SSD de 512GB PCIe NVMe M.2


## Configurando a Máquina Virtual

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

### **Importante!!: caso a ISO não seja reconhecida inicialmente será necessário renomear o nome do arquivo deixando o .ISO minúsculo, assim como está representado na imagem**

## Iniciando a Virtualização da ISO

Após finalizar os passos anteriores você terá a seguinte tela: 

![Captura de tela de 2024-06-13 17-22-36](https://github.com/Mareanx/windows-server-/assets/104228036/8d958936-ec56-41b6-b776-fd043140bfc9)

Configure da forma que achar melhor e prossiga

![Captura de tela de 2024-06-13 17-22-44](https://github.com/Mareanx/windows-server-/assets/104228036/8725be25-c8ba-433c-bca9-97c15c63c2e2)

Clique em "install now" para começar a instalação

![Captura de tela de 2024-06-13 17-22-54](https://github.com/Mareanx/windows-server-/assets/104228036/005fcd1e-7bfb-4e5f-9fac-d83728157d75)

A partir desse ponto, você terá as seguintes opções: 
![Captura de tela de 2024-06-13 17-23-04](https://github.com/Mareanx/windows-server-/assets/104228036/f992adeb-e305-45b8-bf6b-447af568864c)

Nesse caso como eu queria com interface gráfica eu optei pela segunda opção

### **Importante!!!: a opção escolhida definirá se vai ter interface gráfica ou não** 

***


## Personalizando configurações

Após a conclusão dos passos anteriores você terá a seguinte tela: 

![Captura de tela de 2024-06-13 17-40-49](https://github.com/Mareanx/windows-server-/assets/104228036/39474a28-d793-4a12-af4d-efb90378a1e9)

Escolha uma senha segura e finalize

Prontinho, o passo de virtualização está completo 

![Captura de tela de 2024-06-13 17-47-06](https://github.com/Mareanx/windows-server-/assets/104228036/9bb4fc62-e020-42ca-9b34-dace97cd1c95)

Agora vamos começar!!!

