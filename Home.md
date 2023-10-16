_Welcome to the W11-analisando-instalação wiki!_
# INTRODUÇÃO
Com a crescente dependência das tecnologias digitais, a segurança da informação é um tema extremamente relevante no mundo moderno. Uma parte fundamental da segurança da informação é analisar e compreender o tráfego da rede, identificando especificamente ameaças potenciais, monitorizando a atividade e avaliando a utilização da rede. Este trabalho tem como objetivo explorar a análise da quantidade do tráfego de rede em ambiente controlado, com foco na instalação do sistema operacional Windows 11.
O cenário apresentado envolve a captura e análise do tráfego de rede durante e após a instalação do sistema operacional Windows em uma máquina virtual. Os principais objetivos deste trabalho são:
Quantificar o tráfego gerado durante uma instalação do Windows em MB ou GB.
Obter o número de hosts e/ou IPs de destino durante a instalação.
Verificar os hosts e/ou IPs mais comumente usados ​​como alvos durante esse processo. 
A metodologia envolve a instalação de um software de virtualização, a criação de uma máquina virtual Windows e a configuração da captura de pacotes durante o processo de instalação. Para realizar a captura de pacotes, utilizaremos o Wireshark, uma ferramenta bem conhecida para análise de tráfego de rede e escreveremos detalhadamente as etapas para configurar o ambiente de captura e realizar a análise do tráfego. 
Esse projeto foi proposto pelo professor [_**Paulo Henrique Sousa Barbosa**_](https://github.com/agenteph) na disciplina de Segurança de Redes do curso de Ciência da Computação do Instituto Federal de Educação, Ciência e Tecnologia do Maranhão - Campus Imperatriz (IFMA). Projeto feito por [Thiago Queiroz Nascimento](https://github.com/desmonndT).


# METODOLOGIA
Neste estudo, visamos analisar a possível espionagem no sistema operacional Windows, durante e após a instalação, por meio da captura de pacotes de rede em uma máquina virtual. Para alcançar esse objetivo, os seguintes passos foram seguidos:

## 1.Configuração da Infraestrutura
Configuração da MaquinaVirtual(VM): Inicialmente, foi escolhida uma máquina virtual como ambiente de teste. Foi utilizado o software de virtualização VirtualBox, permitindo a criação de uma máquina virtual dedicada ao Windows 11. Durante a etapa de instalaçao, a máquina estava conectada à rede, possibilitando a coleta de dados de rede. Configurou-se a interface de rede da VM para usar "Adaptador Ponte", garantindo a conectividade total à rede.
## 2.Configuração da Captura de Pacotes
Para capturar o tráfego de rede, o software Wireshark foi instalado no sistema host (Linux Mint). Com o Wireshark devidamente configurado, a captura de pacotes foi iniciada, assegurando que a interface de rede do adaptador ponte estivesse selecionada, para capturarmos somente o trafego da VM.
A instalação do Windows na máquina virtual foi iniciada. Durante esse processo, o Wireshark estava em execução, registrando o tráfego de rede em tempo real. A captura de pacotes foi encerrada após um período de aproximadamente 50 a 60 minutos, abrangendo tanto a instalação quanto o uso do sistema operacional Windows após a instalação.
Os resultados da captura foram salvos em um arquivo de registro para análise dos dados capturados.

# RESULTADOS E CONCLUSÃO
O arquivo de trafego gerado ficou com 853,3MB de tamanho.
![image](https://github.com/desmonndT/W11-analisando-espionagem/assets/27284652/7032ac64-d871-44ba-8955-7c2d4a999142)

Ao todo, os hosts e/ou IP de destino somam 120 Ethernet, 337 IPv4, 68 IPv6, 992 TCP e 4237 UDP, um total de 5.754 pacotes de rede durante o processo de instalação e uso do Windows na máquina virtual.
![image](https://github.com/desmonndT/W11-analisando-espionagem/assets/27284652/c425d516-4233-4492-88c7-098a3ee478fb)

Os mais usados foram:
 48:8f:5a:a:93:0f (Ethernet): esse endereço MAC foi responsável por enviar ou receber um total de 1.112.109 pacotes.
![image](https://github.com/desmonndT/W11-analisando-espionagem/assets/27284652/8e5f4e61-b047-472d-9d3a-06c5508bf206)

O endereço IP 192.168.2.204 (IPv4) foi responsavel por  933.755 unidades de dados transmitidas ou recebidas por esse dispositivo específico.
![image](https://github.com/desmonndT/W11-analisando-espionagem/assets/27284652/363f4d94-cdd2-4f78-aaa9-b75295cc06aa)

Na rede IPv6 foram capturados 2.024 pacotes no endereço ff02::c. 
![image](https://github.com/desmonndT/W11-analisando-espionagem/assets/27284652/2f38eeb4-68d6-49fc-b5a0-6630aa5c11ed)

No TCP foram o endereço 45.227.91.64 foi o que maior  enviou/recebeu, foram 361.117 pacotes. 
![image](https://github.com/desmonndT/W11-analisando-espionagem/assets/27284652/cc14ecc1-8d9d-4ff9-a327-9541f31c744e)


Por fim, no UDP o endereço 104.237.170.34 foi o que maior  enviou/recebeu, foram 53.795 pacotes. 
![image](https://github.com/desmonndT/W11-analisando-espionagem/assets/27284652/c1801d31-0893-4b7f-a72c-311924702c31)


_Versão do Windows testada: Windows 11 2022 | versão 22H2_
_Processador: Intel© Core™ i7-6500U CPU @ 2.50GHz × 2_
_Memória ram: 16GB_
_Placa de vídeo: Intel Corporation Skylake GT2 [HD Graphics 520]
_Sistema operacioal: Linux Mint 21.2 "Victoria"_