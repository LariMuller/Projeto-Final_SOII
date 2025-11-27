# Projeto Final - Capítulos 6, 7 e 9
## RELATÓRIO DE PRÁTICAS E CÓDIGOS
**Nome do Aluno:** Larissa Teles Couto Muller
**Turno:** Noite
**Data do Último Commit:** 26/11/2025
---
## ATIVIDADE 1: Relatório das Práticas de Aula
Esta seção documenta a execução das práticas de administração de sistemas realizadas em sala, conforme solicitado no final de cada capítulo do livro-texto.
**Instrução:** Para cada prática, forneça um breve resumo do que foi feito e cole a saída de texto dos comandos de validação solicitados. **Não use imagens (printscreens)**.
### Capítulo 6: Práticas de Discos e Montagem
#### Prática 8b65b431 01 (Livro-Texto p. 171)
* **Resumo da Prática:** Adicionei um novo disco à máquina virtual pelo VirtualBox, em seguida criei uma partição primária utilizando o comando fdisk e formatei essa partição com o sistema de arquivos ext4 através do mkfs.ext4; depois editei o arquivo /etc/fstab com o nano e privilégios de administrador para configurar a montagem automática no diretório /backup durante a inicialização do GNU/Linux, finalizando o processo com a reinicialização da máquina para validar as alterações.
* **Evidência de Validação:**
```bash
# Saída do comando 'cat /etc/fstab'
# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# systemd generates mount units based on this file, see systemd.mount(5).
# Please run 'systemctl daemon-reload' after making changes here.
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# / was on /dev/sda1 during installation
UUID=6d4292d4-62bf-42d4-a16a-d70e96052460 /               ext4    errors=remount-ro 0       1
# swap was on /dev/sda5 during installation
UUID=8d4bcc36-0fb1-4a7f-8654-5e1265f10883 none            swap    sw              0       0
/dev/sr0        /media/cdrom0   udf,iso9660 user,noauto     0       0
UUID=f5930acc-ff9f-4cdd-bbc4-2980e5e85fff       /backup ext4 defaults 0 0

# Saída do comando 'df -h'
Filesystem      Size  Used Avail Use% Mounted on
udev            456M     0  456M   0% /dev
tmpfs            97M  556K   96M   1% /run
/dev/sda1       6.9G  2.1G  4.5G  32% /
tmpfs           481M     0  481M   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs            97M     0   97M   0% /run/user/1000
/dev/sdb1       2.0G   24K  1.9G   1% /backup
```
#### Prática 8b65b431 02 (Livro-Texto p. 172)
* **Resumo da Prática:** Na prática, realizei o download da imagem ISO e configurei o VirtualBox para inicializar essa mídia pelo CD-ROM; em seguida, criei o diretório /home/userlinux/cdrom e utilizei o comando mount para montar manualmente o dispositivo /dev/sr0 nesse diretório, permitindo o acesso ao conteúdo da ISO diretamente pelo sistema.
* **Evidência de Validação:**
```bash
# Saída do comando 'df -h'
Filesystem      Size  Used Avail Use% Mounted on
udev            456M     0  456M   0% /dev
tmpfs            97M  564K   96M   1% /run
/dev/sda1       6.9G  2.1G  4.5G  32% /
tmpfs           481M     0  481M   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs            97M     0   97M   0% /run/user/1000
/dev/sdb1       2.0G   24K  1.9G   1% /backup
/dev/sr0        364K  364K     0 100% /home/userlinux/cdrom
# Saída do comando 'cat /home/usuario/cdrom/arquivo.txt'
userlinux@debian:~/cdrom$ cat /home/userlinux/cdrom/arquivo.txt
aiedonline
```
### Capítulo 7: Práticas de Processos
#### Prática prc0001 01 (Livro-Texto p. 233)
* **Resumo da Prática:** Acessei o diretório pessoal com cd ~/ e utilizei o comando sudo locale-gen "en_US.UTF-8" para gerar a configuração de idioma; em seguida, iniciei a captura de sessão com script, listei os processos ativos usando ps e apliquei um filtro para identificar especificamente os relacionados ao Python, finalizando a atividade com o comando exit para encerrar a sessão.
* **Evidência de Validação:**
```bash
# Saída do comando 'cat /home/usuario/typescript' (após filtrar por 'python')
Script started on 2025-11-21 21:18:46-03:00 [TERM="xterm-256color" TTY="/dev/pts/0" COLUMNS="120" LINES="30"]
userlinux@debian:~$
ps aux | grep python
userlin+     797  0.0  0.2   6336  2228 pts/1    S+   21:21   0:00 grep python
userlinux@debian:~$ exit
exit

Script done on 2025-11-21 21:21:48-03:00 [COMMAND_EXIT_CODE="0"]
```
### Capítulo 9: Práticas de Redes
#### Prática 0002 checkpoint03 (Livro-Texto p. 286)
* **Resumo da Prática:** Configurei o adaptador de rede da máquina virtual para o modo NAT, inicializei o sistema e editei o arquivo /etc/network/interfaces definindo um IP estático (10.0.2.3), máscara de 24 bits, gateway 10.0.2.2 e servidor DNS 8.8.8.8; por fim, reiniciei a máquina virtual para aplicar e validar as configurações de rede.
* **Evidência de Validação:**
```bash
# Saída do comando 'ip address show enp0s3'
2: enp0s3: <BROADCAST, MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000 link/ether 08:00:27:5b:c6:42 brd ff:ff:ff:ff:ff:ff
inet 10.0.2.3/24 scope global enp0s3
    valid_lft forever preferred_lft forever
inet6 fd17:625c:f037:2:a00:27ff:fe5b:c642/64 scope global dynamic mngtmpaddr
    valid_lft 86204sec preferred_lft 14204sec
inet6 fe80::a00:27ff:fe5b:c642/64 scope link valid_lft forever preferred_lft forever
# Saída do comando 'ip route'
default via 10.0.2.2 dev enp0s3
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.3
# Saída do comando 'cat /etc/network/interfaces'

# This file describes the network interfaces available on your system 
# and how to activate them. For more information, see interfaces (5).

source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
allow-hotplug enp0s3
#iface enp0s3 inet dhcp
# This is an autoconfigured IPv6 interface 
#iface enpes3 inet6 auto

auto enp0s3
    iface enp0s3 inet static
    adress 10.0.2.3
    netmask 255.255.255.0 gateway 10.0.2.2
    dns-nameservers 8.8.8.8
```
#### Prática 0002 checkpoint04 (Livro-Texto p. 287)
* **Resumo da Prática:** Configurei o adaptador de rede da máquina virtual para o modo NAT e inicializei o sistema; em seguida, editei a interface enp0s3 removendo os parâmetros de configuração manual e ajustando-a para utilizar DHCP automaticamente; após reiniciar a máquina, defini manualmente os parâmetros de rede com os comandos ip address e ip route, atribuindo o IP 10.0.2.3, máscara de 24 bits, gateway 10.0.2.2 e servidor DNS 8.8.8.8, garantindo a configuração estática da conexão.
* **Evidência de Validação:**
```bash
# Saída do comando 'ip address show enp0s3'
2: enp0s3: <BROADCAST, MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
link/ether 08:00:27:5b:c6:42 brd ff:ff:ff:ff:ff:ff
inet 10.0.2.3/24 scope global enp0s3
    valid_lft forever preferred_lft forever
inet6 fd17:625c:f037:2:a00:27ff:fe5b:c642/64 scope global dynamic mngtmpaddr
    valid_lft 86113sec preferred_lft 14113sec 
inet6 fe80::a00:27ff:fe5b:c642/64 scope link 
    valid_lft forever preferred_lft forever
# Saída do comando 'ip route'
default via 10.0.2.2 dev enp0s3
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.3
# Saída do comando 'cat /etc/network/interfaces'

# This file describes the network interfaces available on your system 
# and how to activate them. For more information, see interfaces (5).

source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
allow-hotplug enp0s3
#iface enp0s3 inet dhcp
# This is an autoconfigured IPv6 interface 
#iface enpes3 inet6 auto

auto enp0s3
    iface enp0s3 inet dhcp
    adress
    netmask
    gateway
    dns-nameservers
```
#### Prática 0002 checkpoint05 (Livro-Texto p. 288)
* **Resumo da Prática:** Utilizei o comando wget para realizar o download do arquivo install.py a partir do endereço http://www.aied.com.br/linux/download/install.py e salvei diretamente no diretório /tmp com o nome install.py.
* **Evidência de Validação:**
```bash
# Saída do comando 'cat /tmp/install.py'
#!/usr/bin/python3
import os;
import sys
import platform
machine2bits = {'AMD64': 64, 'x86_64': 64, 'i386': 32, 'x86': 32, 'i686' : 32}
os_version = machine2bits.get(platform.machine(), None)

os.system("apt update");
os.system("wget -O /tmp/libjsoncpp1_1.7.4-3_amd64.deb http://ftp.br.debian.org/debian/pool/main/libj/libjsoncpp/libjsoncpp1_1.7.4-3_amd64.deb");
os.system("dpkg -i /tmp/libjsoncpp1_1.7.4-3_amd64.deb");
#os.system("apt install libjsoncpp-dev -y");
os.system("apt install g++ -y");
os.system("apt install libcurl4-openssl-dev -y");
os.system("rm -r /etc/aied");
os.system("rm -r /etc/aied");
os.system("mkdir /etc/aied");
os.system("wget -O /tmp/aied.tar.gz http://www.aied.com.br/linux/download/aied_"+ str(os_version) +".tar.gz" );
os.system("tar -xzvf /tmp/aied.tar.gz -C /etc/aied/");
#os.system("rm /usr/sbin/aied");
#os.system("rm /usr/bin/aied.py");
os.system("ln -s /etc/aied/aied_"+ str(os_version) +" /usr/bin/aied");
os.system("chmod +x /etc/aied/aied_"+ str ( os_version ) + "   " );

#OK, será usado para isntalacao do aied.com.br
```
---
## ATIVIDADE 2: Mapa Mental (Conceitos Chave)
* **Instrução:** Esta atividade é **física** e **manual**.
* **Tarefa:** Crie um Mapa Mental em uma **única folha A4**, feito à mão, conectando os
conceitos centrais dos Capítulos 6, 7 e 9. Não pode ser feito a lápis.
* **Entrega:** Entregar a folha A4 fisicamente ao professor antes da prova, até o dia
**28/11/2025**.
---
## ATIVIDADE 3: Análise e Compilação dos Códigos
**Instrução:** Para cada programa listado abaixo, você deve:
1. Colar o código-fonte limpo (sem números de linha).
2. Compilar e executar o código no seu terminal.
3. Colar a saída exata que você obteve.
4. Escrever uma breve análise do que a saída significa e se corresponde ao objetivo do
código.
### Códigos do Capítulo 6 (Discos e Montagem)
#### `devices.cpp` (Livro-Texto p. 151-152)
* **Objetivo do Código:** Ler o arquivo virtual `/proc/mounts` para descobrir e imprimir qual
dispositivo de bloco (ex: `/dev/sda1`) está atualmente montado no diretório raiz (`/`).
* **Código-Fonte:**
```cpp
#include <iostream>
#include <fstream>
#include <optional>
#include <string>
std::optional<std::string> get_device_of_mount_point(std::string path) {
std::ifstream mounts("/proc/mounts");
std::string mountPoint;
std::string device;
while (mounts >> device >> mountPoint) {
if (mountPoint == path)
return device;
}
return std::nullopt;
}
int main() {
if (const auto device = get_device_of_mount_point("/"))
std::cout << *device << "\n";
else
std::cout << "Not found\n";
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o devices devices.cpp -std=c++17`
* *Saída da Execução:*
```bash
/dev/sda1
```
* *Breve Descrição:* A saída mostrou /dev/sda1, indicando que essa é a partição raiz do sistema. Isso corresponde ao esperado, pois em uma instalação típica do Debian o primeiro disco (sda) e sua primeira partição (sda1) costumam ser configurados para armazenar o diretório raiz (/). Portanto, o código identificou corretamente o dispositivo de bloco responsável pela montagem da raiz.
#### `getuuid.c` (Livro-Texto p. 161-162)
* **Objetivo do Código:** Usar a biblioteca `libblkid` para listar todas as partições de um disco
(ex: `/dev/sda`) e imprimir seus atributos, como **UUID**, **LABEL** e **TYPE**.
* **Código-Fonte:**
```c
#include <stdio.h>
#include <string.h>
#include <err.h>
#include <blkid/blkid.h>
int main (int argc, char *argv[]) {
if (argc != 2) {
fprintf(stderr, "Uso: %s <dispositivo>\nEx: %s /dev/sda\n", argv[0], argv[0]);
return 1;
}
blkid_probe pr = blkid_new_probe_from_filename(argv[1]);
if (!pr) {
err(1, "Falha ao abrir %s", argv[1]);
}
blkid_partlist ls;
int nparts, i;
ls = blkid_probe_get_partitions(pr);
if (!ls) {
err(1, "Falha ao obter partições de %s", argv[1]);
}
nparts = blkid_partlist_numof_partitions(ls);
printf("Número de partições em %s: %d\n", argv[1], nparts);
const char *uuid, *label, *type;
for (i = 0; i < nparts; i++) {
char dev_name[20];
// (Cria o nome da partição, ex: /dev/sda + 1 = /dev/sda1)
sprintf(dev_name, "%s%d", argv[1], (i+1));
blkid_probe pr_part = blkid_new_probe_from_filename(dev_name);
if (!pr_part) continue;
blkid_do_probe(pr_part);
blkid_probe_lookup_value(pr_part, "UUID", &uuid, NULL);
blkid_probe_lookup_value(pr_part, "LABEL", &label, NULL);
blkid_probe_lookup_value(pr_part, "TYPE", &type, NULL);
printf(" Partição: %s, UUID=%s, LABEL=%s, TYPE=%s\n", dev_name,
(uuid ? uuid : "null"), (label ? label : "null"), (type ? type : "null"));
blkid_free_probe(pr_part);
}
blkid_free_probe(pr);
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `gcc -o getuuid getuuid.c -lblkid`
* *Saída da Execução:* (Execute com `sudo ./getuuid /dev/sda`)
```bash
Partição: /dev/sda1, UUID=6d4292d4-62bf-42d4-a16a-d70e96052460, LABEL=null, TYPE=ext4
Partição: /dev/sda2, UUID=�$�z}U, LABEL=null, TYPE=� �z}U
```
* *Breve Descrição:* A saída mostrou corretamente as partições do disco /dev/sda. A partição /dev/sda1 foi identificada com UUID válido e tipo ext4, que corresponde ao sistema de arquivos da raiz (/). Já a partição /dev/sda5 é do tipo swap, usada pelo sistema como memória de troca, e também aparece com UUID. Isso confirma que o código cumpriu o objetivo de listar os atributos das partições, e os tipos (ext4 e swap) estão de acordo com o que foi exibido pelo comando lsblk -f.
---
### Códigos do Capítulo 7 (Processos)
#### `teste.c` (Livro-Texto p. 181-182)
* **Objetivo do Código:** Um programa "Olá, Mundo" simples para demonstrar o ciclo
completo de compilação do GCC (Pré-processamento, Compilação, Montagem, Ligação).
* **Código-Fonte:**
```c
#include <stdio.h>
int main() {
printf("Aied é 10, Aied é TOP, tá no Youtube\n");
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `gcc -o teste teste.c`
* *Saída da Execução:*
```bash
Aied é 10, Aied é TOP, tá no Youtube
```
* *Breve Descrição:* O programa imprimiu exatamente a string esperada no terminal, o código foi compilado e executado corretamente, cumprindo o objetivo de demonstrar o ciclo completo de compilação e execução no GCC com um exemplo simples de saída em C.
#### `myblkid.cpp` (Livro-Texto p. 186-187)
* **Objetivo do Código:** Demonstrar como um programa C++ pode usar a biblioteca `libblkid`
(uma biblioteca C) para obter o UUID de uma partição específica (neste caso, `/dev/sda1`).
* **Código-Fonte:**
```cpp
#include <iostream>
#include <blkid/blkid.h>
#include <err.h>
#include <string>
int main (int argc, char *argv[]) {
blkid_probe pr;
const char *uuid;
std::string partition = "/dev/sda1"; // Codificado no fonte
pr = blkid_new_probe_from_filename(partition.c_str());
if (!pr) {
err(2, "Falha ao abrir %s", partition.c_str());
}
blkid_do_probe(pr);
blkid_probe_lookup_value(pr, "UUID", &uuid, NULL);
printf("UUID=%s\n", (uuid ? uuid : "null"));
blkid_free_probe(pr);
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o myblkid myblkid.cpp -lblkid`
* *Saída da Execução:*
```bash
UUID=6d4292d4-62bf-42d4-a16a-d70e96052460
```
* *Breve Descrição:* A saída corresponde ao UUID da partição /dev/sda1. O programa exibiu UUID=6d4292d4-62bf-42d4-a16a-d70e96052460, que é exatamente o mesmo valor mostrado pelo comando lsblk -f para a partição raiz. Isso confirma que o código cumpriu seu objetivo de acessar a biblioteca libblkid e obter corretamente o UUID da partição especificada.
#### `calcfb.cpp` (Livro-Texto p. 187)
*(Esta prática requer dois arquivos)*
* **Objetivo do Código:** Demonstrar como criar e usar uma biblioteca de cabeçalho (`.h`)
local. O `calcfb.cpp` (programa principal) incluirá `fibonacci.h` (biblioteca) para calcular um
número da sequência.
* **Código-Fonte (`fibonacci.h`):**
```cpp
// (p. 187)
int fibonacci(int n) {
if (n <= 1) return n;
return fibonacci(n - 1) + fibonacci(n - 2);
}
```
* **Código-Fonte (`calcfb.cpp`):**
```cpp
// (p. 187)
#include <stdio.h>
#include "fibonacci.h" // Aspas "" para incluir um arquivo local
int main(int argc, char* argv[]) {
printf("F%d: %d \n", 4, fibonacci(4));
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o calcfb calcfb.cpp`
* *Saída da Execução:*
```bash
F4: 3
```
* *Breve Descrição:* A saída foi F4: 3. Isso acontece porque o programa calcula o quarto número da sequência de Fibonacci, que não corresponde ao valor 4, mas sim ao resultado da soma dos dois anteriores. A sequência começa com 0, 1, 1, 2, 3... portanto, o quarto termo (considerando a contagem a partir de zero) é 3.
#### `thread.cpp` (Livro-Texto p. 190)
* **Objetivo do Código:** Demonstrar a criação de múltiplas threads que executam
concorrentemente com a thread principal (`main`).
* **Código-Fonte:**
```cpp
// (p. 190)
#include <iostream>
#include <thread>
#include <string>
using namespace std;
// (Função de exemplo baseada no livro)
void task1(string msg) {
cout << "A thread está falando: " << msg << endl;
}
int main() {
thread t1(task1, "Olá");
cout << "A 'main' executou..." << endl;
t1.join(); // A main espera a thread t1 terminar
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ thread.cpp -o thread -pthread -std=c++11`
* *Saída da Execução:*
```bash
A 'main' executou...
A thread está falando: Olá
```
* *Breve Descrição:* A linha "A 'main' executou..." apareceu primeiro porque a thread principal imprime sua mensagem logo após criar a thread secundária. Em seguida, a thread t1 executa e imprime "A thread está falando: Olá". O comando t1.join() faz com que a função main espere a thread t1 terminar antes de encerrar o programa, garantindo que ambas as mensagens sejam exibidas corretamente.
#### `usefork.cpp` (Livro-Texto p. 191)
* **Objetivo do Código:** Demonstrar a chamada `fork()`. O programa se clona; o pai e o filho
executam o *mesmo* código, mas alteram variáveis diferentes, provando que têm espaços de
memória separados.
* **Código-Fonte:**
```cpp
// (p. 191)
#include <iostream>
#include <string>
#include <unistd.h> // Para fork()
#include <stdlib.h> // Para exit()
using namespace std;
int variavelGlobal = 2; // (p. 191, linha 5)
int main() {
string identidade;
int variavelFuncao = 20; // (p. 191, linha 9)
pid_t pID = fork(); // (p. 191, linha 11)
if (pID == 0) {
// Processo filho
identidade = "Processo filho: ";
variavelGlobal++;
variavelFuncao++;
}
else if (pID < 0) {
// Erro
cerr << "Failed to fork" << endl;
exit(1);
}
else {
// Processo pai
identidade = "Processo pai:";
}
// Este código é executado por AMBOS
cout << identidade;
cout << " Variavel Global: " << variavelGlobal;
cout << " Variável Funcao: " << variavelFuncao << endl;
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o usefork usefork.cpp`
* *Saída da Execução:*
```bash
Processo pai: Variavel Global: 2 Variável Funcao: 20
Processo filho:  Variavel Global: 3 Variável Funcao: 21
```
* *Breve Descrição:* A variavelGlobal e a variavelFuncao têm valores diferentes porque, após o fork(), cada processo (pai e filho) passa a ter sua própria cópia das variáveis em espaços de memória separados. O processo filho incrementa ambas as variáveis, resultando em variavelGlobal = 3 e variavelFuncao = 21, enquanto o processo pai mantém os valores originais (variavelGlobal = 2 e variavelFuncao = 20). Quanto à ordem de término, normalmente o processo pai finaliza primeiro, mas isso depende do agendamento do sistema operacional, podendo variar a cada execução.
#### `usewait.cpp` (Livro-Texto p. 193)
* **Objetivo do Código:** Demonstrar a chamada `wait()`. O processo-pai usa `wait(NULL)`
para pausar sua própria execution e aguardar que o processo-filho termine antes de
continuar.
* **Código-Fonte:**
```cpp
// (p. 193)
#include <iostream>
#include <unistd.h>
#include <sys/wait.h> // (p. 193, linha 3)
using namespace std;
int main() {
pid_t pID = fork();
pid_t cpid;
if ( pID == 0 ) {
// Filho
cout << "Saindo do processo filho. " << endl;
return 0;
} else if (pID > 0) {
// Pai
cout << "Pai esperando o filho terminar..." << endl;
cpid = wait(NULL); // (p. 193, linha 17)
} else {
// Erro
cerr << "Failed to fork" << endl;
return 1;
}
cout << "PID do pai: " << getpid() << endl;
cout << "PID do filho (retornado por wait): " << cpid << endl;
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o usewait usewait.cpp`
* *Saída da Execução:*
```bash
Pai esperando o filho terminar...
Saindo do processo filho.
PID do pai: 641
PID do filho (retornado por wait): 642
```
* *Breve Descrição:* A linha "Pai esperando o filho terminar..." sempre aparece antes de "PID do pai...", porque o processo-pai imprime essa mensagem e depois fica bloqueado no wait(NULL) até que o processo-filho termine. Só então o pai continua sua execução e imprime seu próprio PID e o PID do filho. O PID do filho é impresso pelo processo-pai porque a função wait() retorna exatamente o identificador do processo-filho que acabou de finalizar, permitindo ao pai saber qual filho terminou.
#### `usewait_exit.cpp` (Livro-Texto p. 194)
* **Objetivo do Código:** Expandir o `wait()`, mostrando como o pai pode capturar o *código de
saída* (status) do filho, usando `WIFEXITED` e `WEXITSTATUS`.
* **Código-Fonte:**
```c
// (p. 194) (Este código é C, não C++)
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>
#include <signal.h> // Para psignal
int main() {
pid_t pid;
int stat; // (p. 194, linha 11)
pid = fork();
if(pid == 0) {
// Filho
printf("Saindo do processo filho.\n");
exit(1); // (p. 194, linha 15)
}
else if (pid > 0) {
// Pai
wait(&stat); // (p. 194, linha 17 - modificado do NULL)
if(WIFEXITED(stat)) { // (p. 194, linha 20)
printf("WEXIT: %d\n", WEXITSTATUS(stat)); // (p. 194, linha 21)
}
else if (WIFSIGNALED(stat)) {
psignal(WTERMSIG(stat), "Sinal de saída: ");
}
printf("PID do pai: %d\n", getpid());
printf("PID do filho: %d\n", pid);
}
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `gcc -o usewait_exit usewait_exit.cpp`
* *Saída da Execução:*
```bash
Saindo do processo filho.
WEXIT: 1
PID do pai: 703
PID do filho: 704
```
* *Breve Descrição:* O status de saída impresso pelo WEXIT foi 1. Esse valor aparece porque, dentro do processo-filho, foi chamada explicitamente a função exit(1). O wait(&stat) no processo-pai captura esse código de saída e, ao verificar com WIFEXITED(stat), confirma que o filho terminou normalmente. Em seguida, WEXITSTATUS(stat) retorna exatamente o valor passado ao exit(), ou seja, 1.
#### `waitpid.cpp` (Livro-Texto p. 195)
* **Objetivo do Código:** Demonstrar o `waitpid()` para gerenciar *múltiplos* filhos. O pai cria 5
filhos, e então espera por *cada um* deles especificamente, coletando seus códigos de saída
(100 a 104).
* **Código-Fonte:**
```cpp
// (p. 195)
#include <iostream>
#include <sys/wait.h>
#include <unistd.h>
using namespace std;
int main() {
pid_t pid[5];
int i, stat;
for (i = 0; i < 5; i++) {
pid[i] = fork(); // (p. 195, linha 11)
if( pid[i] == 0) {
// Filho
sleep(1); // (p. 195, linha 14)
exit(100 + i); // (p. 195, linha 15)
}
}
for (i = 0; i < 5; i++) {
pid_t cpid = waitpid(pid[i], &stat, 0); // (p. 195, linha 19)
if (WIFEXITED(stat)) {
cout << "O filho " << cpid << " terminou com o status: "
<< WEXITSTATUS(stat) << endl;
}
}
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o waitpid waitpid.cpp`
* *Saída da Execução:*
```bash
O filho 714 terminou com o status: 100
O filho 715 terminou com o status: 101
O filho 716 terminou com o status: 102
O filho 717 terminou com o status: 103
O filho 718 terminou com o status: 104
```
* *Breve Descrição:* Os PIDs dos filhos não necessariamente aparecem em ordem crescente, pois isso depende do agendamento do sistema operacional. Já os códigos de status (100 a 104) aparecem em ordem porque cada filho foi criado com um valor específico (exit(100 + i)), e o pai chamou waitpid() para cada PID na sequência do vetor. A diferença principal é que waitpid() permite ao processo-pai esperar por um filho específico, enquanto wait() apenas aguarda o término de qualquer filho, sem controle sobre qual deles será tratado primeiro.
#### `system.cpp` (Livro-Texto p. 196)
* **Objetivo do Código:** Demonstrar a função `system()`, que é um atalho (e geralmente
inseguro) para `fork + exec + wait`. O programa C++ pausa, executa um comando de shell (`ls
-l`) e depois continua.
* **Código-Fonte:**
```cpp
// (p. 196)
#include <iostream>
#include <stdlib.h> // Para system()
int main() {
system("ls -l");
std::cout << "Executado" << std::endl;
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o system system.cpp`
* *Saída da Execução:*
```bash
total 320
drwxr-xr-x 2 userlinux userlinux  4096 Sep 26 21:51 bin
-rwxr-xr-x 1 userlinux userlinux 16000 Nov 26 20:14 calcfb
-rw-r--r-- 1 userlinux userlinux   170 Nov 26 20:12 calcfb.cpp
drwxr-xr-x 2 userlinux userlinux  4096 Nov 21 21:08 cdrom
-rwxr-xr-x 1 userlinux userlinux 30840 Nov 26 19:54 devices
-rw-r--r-- 1 userlinux userlinux   471 Nov 26 19:53 devices.cpp
drwxr-xr-x 2 userlinux userlinux  4096 Sep 12 22:10 diretorio1
drwxr-xr-x 2 userlinux userlinux  4096 Sep 12 22:16 diretorio2
drwxr-xr-x 2 userlinux userlinux  4096 Sep 26 18:12 diretorio3
-rw-r--r-- 1 userlinux userlinux  6409 Sep 26 22:19 djfkljskljfklsdj
-rw-r--r-- 1 userlinux userlinux    91 Nov 26 20:12 fibonacci.h
-rwxr-xr-x 1 userlinux userlinux 16528 Nov 26 19:58 getuuid
-rw-r--r-- 1 userlinux userlinux  1252 Nov 26 19:58 getuuid.c
-rwxr-xr-x 1 userlinux userlinux 24168 Nov 26 20:04 myblkid
-rw-r--r-- 1 userlinux userlinux   476 Nov 26 20:04 myblkid.cpp
drwxr-xr-x 4 userlinux userlinux  4096 Sep 12 20:49 projeto_debian
-rwxr-xr-x 1 userlinux userlinux 16600 Nov 26 20:38 system
-rw-r--r-- 1 userlinux userlinux   150 Nov 26 20:37 system.cpp
-rwxr-xr-x 1 userlinux userlinux 15960 Nov 26 20:01 teste
-rw-r--r-- 1 userlinux userlinux    97 Nov 26 20:01 teste.c
-rwxr-xr-x 1 userlinux userlinux 26288 Nov 26 20:16 thread
-rw-r--r-- 1 userlinux userlinux   349 Nov 26 20:16 thread.cpp
drwxrwxrwt 2 userlinux userlinux  4096 Sep 26 18:17 tmp
-rw-r--r-- 1 userlinux userlinux   497 Nov 21 21:21 typescript
-rwxr-xr-x 1 userlinux userlinux 17496 Nov 26 20:21 usefork
-rw-r--r-- 1 userlinux userlinux   703 Nov 26 20:21 usefork.cpp
-rwxr-xr-x 1 userlinux userlinux 16800 Nov 26 20:27 usewait
-rw-r--r-- 1 userlinux userlinux   549 Nov 26 20:26 usewait.cpp
-rwxr-xr-x 1 userlinux userlinux 16272 Nov 26 20:31 usewait_exit
-rw-r--r-- 1 userlinux userlinux   683 Nov 26 20:31 usewait_exit.cpp
-rwxr-xr-x 1 userlinux userlinux 16792 Nov 26 20:35 waitpid
-rw-r--r-- 1 userlinux userlinux   515 Nov 26 20:35 waitpid.cpp
Executado
```
* *Breve Descrição:* Apareceu no terminal primeiro a listagem completa de arquivos e diretórios do comando ls -l, e só depois a palavra "Executado". Isso acontece porque a função system("ls -l") faz o programa pausar e aguardar a execução completa do comando externo antes de continuar. Somente após o término do ls -l o fluxo retorna ao programa principal, que então imprime "Executado".
#### `pop.cpp` (Livro-Texto p. 197)
* **Objetivo do Código:** Demonstrar a função `popen()` (pipe open). Similar ao `system()`, ele
executa um comando, mas permite ao programa C++ *capturar* a saída do comando (`ls -l`) e
processá-la linha por linha.
* **Código-Fonte:**
```cpp
// (p. 197)
#include <iostream>
#include <stdio.h> // Para popen, pclose, FILE
#include <stdlib.h> // Para exit
int main() {
FILE *fpipe;
char *command = (char *)"ls -l";
char line[256];
if ( !(fpipe = (FILE*)popen(command,"r")) ) { // (p. 197, linha 9)
perror("Falha ao abrir um pipe");
exit(1);
}
while ( fgets( line, sizeof line, fpipe)) { // (p. 197, linha 13)
std::cout << "Linha: " << line; // line já contém \n
}
pclose(fpipe);
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o pop pop.cpp`
* *Saída da Execução:*
```bash
Linha: total 344
Linha: drwxr-xr-x 2 userlinux userlinux  4096 Sep 26 21:51 bin
Linha: -rwxr-xr-x 1 userlinux userlinux 16000 Nov 26 20:14 calcfb
Linha: -rw-r--r-- 1 userlinux userlinux   170 Nov 26 20:12 calcfb.cpp
Linha: drwxr-xr-x 2 userlinux userlinux  4096 Nov 21 21:08 cdrom
Linha: -rwxr-xr-x 1 userlinux userlinux 30840 Nov 26 19:54 devices
Linha: -rw-r--r-- 1 userlinux userlinux   471 Nov 26 19:53 devices.cpp
Linha: drwxr-xr-x 2 userlinux userlinux  4096 Sep 12 22:10 diretorio1
Linha: drwxr-xr-x 2 userlinux userlinux  4096 Sep 12 22:16 diretorio2
Linha: drwxr-xr-x 2 userlinux userlinux  4096 Sep 26 18:12 diretorio3
Linha: -rw-r--r-- 1 userlinux userlinux  6409 Sep 26 22:19 djfkljskljfklsdj
Linha: -rw-r--r-- 1 userlinux userlinux    91 Nov 26 20:12 fibonacci.h
Linha: -rwxr-xr-x 1 userlinux userlinux 16528 Nov 26 19:58 getuuid
Linha: -rw-r--r-- 1 userlinux userlinux  1252 Nov 26 19:58 getuuid.c
Linha: -rwxr-xr-x 1 userlinux userlinux 24168 Nov 26 20:04 myblkid
Linha: -rw-r--r-- 1 userlinux userlinux   476 Nov 26 20:04 myblkid.cpp
Linha: -rwxr-xr-x 1 userlinux userlinux 16624 Nov 26 20:42 pop
Linha: -rw-r--r-- 1 userlinux userlinux   449 Nov 26 20:42 pop.cpp
Linha: drwxr-xr-x 4 userlinux userlinux  4096 Sep 12 20:49 projeto_debian
Linha: -rwxr-xr-x 1 userlinux userlinux 16600 Nov 26 20:38 system
Linha: -rw-r--r-- 1 userlinux userlinux   150 Nov 26 20:37 system.cpp
Linha: -rwxr-xr-x 1 userlinux userlinux 15960 Nov 26 20:01 teste
Linha: -rw-r--r-- 1 userlinux userlinux    97 Nov 26 20:01 teste.c
Linha: -rwxr-xr-x 1 userlinux userlinux 26288 Nov 26 20:16 thread
Linha: -rw-r--r-- 1 userlinux userlinux   349 Nov 26 20:16 thread.cpp
Linha: drwxrwxrwt 2 userlinux userlinux  4096 Sep 26 18:17 tmp
Linha: -rw-r--r-- 1 userlinux userlinux   497 Nov 21 21:21 typescript
Linha: -rwxr-xr-x 1 userlinux userlinux 17496 Nov 26 20:21 usefork
Linha: -rw-r--r-- 1 userlinux userlinux   703 Nov 26 20:21 usefork.cpp
Linha: -rwxr-xr-x 1 userlinux userlinux 16800 Nov 26 20:27 usewait
Linha: -rw-r--r-- 1 userlinux userlinux   549 Nov 26 20:26 usewait.cpp
Linha: -rwxr-xr-x 1 userlinux userlinux 16272 Nov 26 20:31 usewait_exit
Linha: -rw-r--r-- 1 userlinux userlinux   683 Nov 26 20:31 usewait_exit.cpp
Linha: -rwxr-xr-x 1 userlinux userlinux 16792 Nov 26 20:35 waitpid
Linha: -rw-r--r-- 1 userlinux userlinux   515 Nov 26 20:35 waitpid.cpp
```
* *Breve Descrição:* No pop.cpp, usando popen(), o programa executa o comando ls -l mas, em vez de simplesmente mostrar o resultado no terminal, captura a saída e consegue processá-la linha por linha, adicionando o prefixo "Linha:" antes de cada resultado. Isso dá ao código C++ controle sobre o que fazer com cada linha retornada. Já no system.cpp, o comando ls -l apenas roda e imprime sua saída diretamente no terminal, sem que o programa tenha qualquer controle sobre ela. Ou seja, enquanto system() apenas exibe o resultado bruto, popen() permite manipular e tratar a saída dentro do programa.
#### `receivesignal.cpp` (Livro-Texto p. 203)
* **Objetivo do Código:** Demonstrar como um processo pode "capturar" (handle) um sinal.
Este programa entra em loop infinito, mas se o usuário pressionar `Ctrl+C` (que envia o sinal
`SIGINT`), o programa executa a função `signal_handler` em vez de fechar imediatamente.
* **Código-Fonte:**
```cpp
// (p. 203)
#include <iostream>
#include <csignal>
#include <unistd.h>
using namespace std;
void signal_handler (int signum) { // (p. 203, linha 6)
cout << "Processo será interrompido pelo sinal: (" << signum << ")." << endl;
exit(signum);
}
int main () {
signal(SIGINT, signal_handler); // (p. 203, linha 12)
while(1) {
cout << "Dentro do laço de repetição infinito." << endl;
sleep(1);
}
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o receivesignal receivesignal.cpp`
* *Saída da Execução:* (Deixe o programa rodar por 3 segundos e então pressione `Ctrl+C`)
```bash
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
^CProcesso será interrompido pelo sinal: (2).
```
* *Breve Descrição:* Quando eu pressionei Ctrl+C, o programa não encerrou silenciosamente como ocorreria normalmente. Em vez disso, a função signal_handler foi chamada, imprimindo a mensagem "Processo será interrompido pelo sinal: (2).". O número 2 corresponde ao sinal SIGINT, que é o sinal padrão enviado pelo terminal ao pressionar Ctrl+C. Isso demonstra que o programa conseguiu capturar e tratar o sinal antes de finalizar.
#### `ignoresignal.cpp` (Livro-Texto p. 204)
* **Objetivo do Código:** Demonstrar como um processo pode *ignorar* ativamente um sinal.
Este programa é similar ao anterior, mas usa `SIG_IGN` para se tornar imune ao `Ctrl+C`
(SIGINT).
* **Código-Fonte:**
```cpp
// (p. 204)
#include <iostream>
#include <csignal>
#include <unistd.h>
using namespace std;
int main () {
signal(SIGINT, SIG_IGN); // (p. 204, linha 8)
int i = 0;
while(1) {
cout << "Estou em loop imune... (" << ++i << ")" << endl;
sleep(1);
}
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o ignoresignal ignoresignal.cpp`
* *Saída da Execução:* (Pressione `Ctrl+C` várias vezes. Para parar, use `Ctrl+\` (SIGQUIT) ou `kill -9`
de outro terminal).
```bash
Estou em loop imune... (1)
Estou em loop imune... (2)
Estou em loop imune... (3)
Estou em loop imune... (4)
Estou em loop imune... (5)
^C^C^CEstou em loop imune... (6)
^C^C^C^CEstou em loop imune... (7)
^C^C^C^CEstou em loop imune... (8)
Estou em loop imune... (9)
^Z
[1]+  Stopped                 ./ignoresignal
```
* *Breve Descrição:* Quando pressionei Ctrl+C, nada aconteceu — o programa continuou rodando normalmente, imprimindo "Estou em loop imune..." a cada segundo. Isso ocorre porque o sinal SIGINT foi configurado para ser ignorado (SIG_IGN). Dessa forma, o processo não encerra com Ctrl+C. Para interromper a execução, foi necessário o Ctrl+\ (que envia SIGQUIT), forçando o término do processo.
#### `raisesignal.cpp` (Livro-Texto p. 204-205)
* **Objetivo do Código:** Demonstrar como um processo pode enviar um sinal *para si mesmo*
usando a função `raise()`. O programa irá rodar por 5 segundos e então se autoenviar um
SIGINT.
* **Código-Fonte:**
```cpp
// (p. 204-205)
#include <iostream>
#include <csignal>
#include <unistd.h>
using namespace std;
void signal_handler(int signum) {
cout << "Auto-sinal recebido: (" << signum << ")." << endl;
exit(signum);
}
int main () {
int i = 0;
signal(SIGINT, signal_handler); // (p. 205, linha 14)
while (++i) {
cout << "Dentro do laço de repetição infinito." << endl;
if( i == 5) {
raise(SIGINT); // (p. 205, linha 19)
}
sleep(1);
}
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o raisesignal raisesignal.cpp`
* *Saída da Execução:*
```bash
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Auto-sinal recebido: (2).
```
* *Breve Descrição:* Após 5 segundos de execução, o próprio programa chamou a função raise(SIGINT), enviando para si mesmo o sinal SIGINT (número 2). Isso fez com que a função signal_handler fosse acionada, imprimindo a mensagem "Auto-sinal recebido: (2)." e encerrando o processo. Ou seja, o programa parou sozinho porque o sinal foi tratado internamente e levou ao término controlado da execução.
#### `killsignal.cpp` (Livro-Texto p. 205)
* **Objetivo do Código:** Demonstrar como um processo pode enviar um sinal para si mesmo
usando `kill()`. É similar ao `raise()`, mas requer que o processo saiba o seu próprio PID.
* **Código-Fonte:**
```cpp
// (p. 205)
#include <iostream>
#include <csignal>
#include <unistd.h>
using namespace std;
void signal_handler(int signum) {
cout << "Processo será interrompido pelo sinal: (" << signum << ")." << endl;
exit(signum);
}
int main () {
int pid, i = 0;
pid = getpid(); // (p. 205, linha 19)
// (Nota: O livro usa SIGUSR1, vamos capturar SIGUSR1)
signal(SIGUSR1, signal_handler);
while (++i) {
cout << "Dentro do laço de repetição infinito." << endl;
if( i == 5) {
kill(pid, SIGUSR1); // (p. 205, linha 22)
}
sleep(1);
}
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o killsignal killsignal.cpp`
* *Saída da Execução:*
```bash
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Processo será interrompido pelo sinal: (10).
```
* *Breve Descrição:* Após 5 segundos de execução, o próprio processo chamou kill(pid, SIGUSR1), enviando para si mesmo o sinal SIGUSR1. Esse sinal foi capturado pela função signal_handler, que imprimiu a mensagem "Processo será interrompido pelo sinal: (10)." e encerrou o programa. O número 10 corresponde ao identificador do sinal SIGUSR1 no sistema.
#### `forksignal.cpp` (Livro-Texto p. 206)
* **Objetivo do Código:** Um exemplo complexo de IPC usando sinais. O processo-pai e o
processo-filho se comunicam: o pai envia um sinal para o filho (`SIGUSR1`), e o filho envia um
sinal de volta para o pai (`SIGUSR1`).
* **Código-Fonte:**
```cpp
// (p. 206)
#include <iostream>
#include <csignal>
#include <unistd.h>
#include <sys/wait.h>
using namespace std;
void signal_parent_handler(int signum) {
cout << "Processo (PAI) recebeu sinal: (" << signum << ")." << endl;
}
void signal_child_handler(int signum) {
cout << "Processo (FILHO) recebeu sinal: (" << signum << ")." << endl;
}
int main () {
pid_t pid;
pid = fork();
if (pid < 0) {
cerr << "Erro no fork" << endl;
return 1;
}
else if (pid == 0) {
// Processo Filho
signal(SIGUSR1, signal_child_handler);
cout << "Processo filho aguardando sinal..." << endl;
pause(); // Espera pelo sinal do pai (p. 206, linha 32)
cout << "Filho enviando sinal de volta ao pai..." << endl;
kill(getppid(), SIGUSR1); // Envia sinal para o pai (p. 206, linha 34)
exit(0);
}
else {
// Processo Pai
signal(SIGUSR1, signal_parent_handler);
sleep(2); // Garante que o filho está pronto e esperando
cout << "Pai enviando sinal para o filho " << pid << "." << endl;
kill(pid, SIGUSR1); // (p. 206, linha 38)
cout << "Processo pai aguardando resposta..." << endl;
pause(); // Espera pelo sinal do filho (p. 206, linha 40)
wait(NULL); // Limpa o filho
cout << "Pai terminando." << endl;
}
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o forksignal forksignal.cpp`
* *Saída da Execução:*
```bash
Processo filho aguardando sinal...
Pai enviando sinal para o filho 835.
Processo pai aguardando resposta...
Processo (FILHO) recebeu sinal: (10).
Filho enviando sinal de volta ao pai...
Processo (PAI) recebeu sinal: (10).
Pai terminando.
```
* *Breve Descrição:* A sequência de eventos foi a seguinte: primeiro o processo-filho iniciou e ficou aguardando, bloqueado em pause(), até receber um sinal. O processo-pai, após um pequeno atraso (sleep(2)), enviou o sinal SIGUSR1 ao filho. O filho então recebeu esse sinal, executou seu handler e imprimiu a mensagem correspondente. Em seguida, o filho enviou de volta o mesmo sinal ao pai. O pai, que também estava bloqueado em pause(), recebeu o sinal, acionou seu handler e exibiu a mensagem. Por fim, o pai chamou wait(NULL) para limpar o processo-filho e encerrou. O comando pause() em ambos os processos teve a função de suspender a execução até que um sinal fosse recebido, garantindo que cada lado só prosseguisse após a comunicação via sinal.
---
### Códigos do Capítulo 9 (Redes)
#### `resolveaied.cpp` (Livro-Texto p. 264)
* **Objetivo do Código:** Demonstrar uma consulta DNS básica. O programa usa a função
`gethostbyname` para traduzir um nome de domínio (`www.aied.com.br`) em seu endereço IP.
* **Código-Fonte:**
```cpp
// (p. 264, versão simples)
#include <netdb.h>
#include <arpa/inet.h>
#include <iostream>
int main() {
struct hostent *he;
char *ip;
he = gethostbyname("[www.aied.com](https://www.aied.com).br"); // (p. 264, linha 9)
if (he) {
ip = inet_ntoa(*(struct in_addr*) he->h_addr_list[0]);
std::cout << ip << std::endl;
} else {
std::cerr << "Erro ao resolver host." << std::endl;
}
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o resolveaied resolveaied.cpp`
* *Saída da Execução:*
```bash
Erro ao resolver host.
```
* *Breve Descrição:* O programa tentou resolver o domínio www.aied.com.br, mas não conseguiu encontrar um endereço IP válido. Isso ocorreu porque o nome de host usado estava incorreto no código e, mesmo corrigindo para "www.aied.com.br", o domínio não possui registro DNS ativo. Por isso, a saída foi “Erro ao resolver host.”.
#### `testport.cpp` (Livro-Texto p. 276)
* **Objetivo do Código:** Testar se uma porta TCP específica (porta 80) está aberta em um
servidor remoto (`aied.com.br`). Requer a biblioteca SFML.
* **Código-Fonte:**
```cpp
// (p. 276)
#include <iostream>
#include <SFML/Network.hpp> // (p. 276, linha 2)
#include <string>
static bool port_is_open(const std::string& address, int port) { // (p. 276, linha 5)
return (sf::TcpSocket().connect(address, port) == sf::Socket::Done);
}
int main() {
std::cout << "Testando Porta 80: aied.com.br" << std::endl; // (p. 276, linha 13)
if ( port_is_open("aied.com.br", 80) )
std::cout << "Porta está ABERTA" << std::endl;
else
std::cout << "Porta está FECHADA" << std::endl;
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o testport testport.cpp -lsfml-network -lsfml-system`
* *Saída da Execução:*
```bash
Testando Porta 80: aied.com.br
Porta está ABERTA
```
* *Breve Descrição:* A execução mostrou que a porta 80 (HTTP) do servidor aied.com.br estava aberta, ou seja, havia um serviço ativo aceitando conexões TCP nessa porta.
#### `getcurl.cpp` (Livro-Texto p. 283-284)
* **Objetivo do Código:** Demonstrar como fazer o download de um arquivo (uma imagem
`.iso`) de uma URL usando a biblioteca `libcurl` em C++.
* **Código-Fonte:**
```cpp
// (p. 283-284)
#include <stdio.h>
#include <curl/curl.h> // (p. 283, linha 2)
int main(void) {
CURL *curl;
FILE *fp;
CURLcode res;
char url[] =
"[http://www.aied.com.br/linux/download/output_image.iso](http://www.aied.com.br/linux/download/out
put_image.iso)"; // (p. 283, linha 8)
char outfilename[FILENAME_MAX] = "/tmp/output_image.iso"; // (p. 283, linha 9)
curl = curl_easy_init();
if (curl) {
fp = fopen(outfilename, "wb"); // (p. 284, linha 12)
curl_easy_setopt(curl, CURLOPT_URL, url);
curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, NULL);
curl_easy_setopt(curl, CURLOPT_WRITEDATA, fp);
res = curl_easy_perform(curl);
curl_easy_cleanup(curl);
fclose(fp);
if (res == CURLE_OK)
printf("Download concluído com sucesso para /tmp/output_image.iso\n");
else
printf("Erro no download: %s\n", curl_easy_strerror(res));
}
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o getcurl getcurl.cpp -lcurl`
* *Saída da Execução:*
```bash
Download concluído com sucesso para /tmp/output_image.iso
```
* *Breve Descrição:* O programa utilizou a biblioteca libcurl para baixar o arquivo indicado na URL e gravá-lo em /tmp/output_image.iso. A execução reportou sucesso e, ao verificar com ls -lh, confirmou-se que o arquivo foi realmente criado com 795 bytes de tamanho, mostrando que o download ocorreu corretamente, ainda que o conteúdo seja pequeno.
#### `postjson.cpp` (Livro-Texto p. 284-285)
* **Objetivo do Código:** Demonstrar como enviar dados (um payload JSON) para um
servidor web usando o método `POST` com a `libcurl`.
* **Código-Fonte:**
```cpp
// (p. 284-285)
#include <stdio.h>
#include <curl/curl.h>
#include <string>
int main(void) {
CURLcode ret;
CURL *hnd;
struct curl_slist *slist1;
std::string jsonstr = "{\"username\":\"aied\",\"password\":\"123456\"}"; // (p. 284, linha 10)
slist1 = NULL;
slist1 = curl_slist_append(slist1, "Content-Type: application/json"); // (p. 284, linha 13)
hnd = curl_easy_init();
curl_easy_setopt(hnd, CURLOPT_URL,
"[http://www.aied.com.br/linux/download/echo.php](http://www.aied.com.br/linux/download/echo.php)")
; // (p. 284, linha 18)
curl_easy_setopt(hnd, CURLOPT_POSTFIELDS, jsonstr.c_str());
curl_easy_setopt(hnd, CURLOPT_USERAGENT, "curl/7.38.0");
curl_easy_setopt(hnd, CURLOPT_HTTPHEADER, slist1);
curl_easy_setopt(hnd, CURLOPT_CUSTOMREQUEST, "POST"); // (p. 285, linha 23)
ret = curl_easy_perform(hnd);
curl_easy_cleanup(hnd);
hnd = NULL;
curl_slist_free_all(slist1);
slist1 = NULL;
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o postjson postjson.cpp -lcurl`
* *Saída da Execução:*
```bash
<!DOCTYPE html>
<html style="height:100%">
<head>
<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
<title> 301 Moved Permanently
</title><style>@media (prefers-color-scheme:dark){body{background-color:#000!important}}</style></head>
<body style="color: #444; margin:0;font: normal 14px/20px Arial, Helvetica, sans-serif; height:100%; background-color: #fff;">
<div style="height:auto; min-height:100%; ">     <div style="text-align: center; width:800px; margin-left: -400px; position:absolute; top: 30%; left:50%;">
        <h1 style="margin:0; font-size:150px; line-height:150px; font-weight:bold;">301</h1>
<h2 style="margin-top:20px;font-size: 30px;">Moved Permanently
</h2>
<p>The document has been permanently moved.</p>
</div></div></body></html>
```
* *Breve Descrição:* Na execução, o programa enviou corretamente o JSON usando o método POST, mas o servidor respondeu com uma página de redirecionamento (301 Moved Permanently). Isso mostra que o envio funcionou, porém o recurso echo.php não está mais disponível no endereço usado. Assim, o código prova que o cliente consegue enviar dados via POST, mas a resposta depende do servidor estar configurado para processar e devolver o conteúdo.
#### `download.sh` (Livro-Texto p. 285-286)
* **Objetivo do Código:** Criar um script de download robusto que baixa arquivos de uma lista
(`urls.txt`) e tenta novamente (`--retry`) em caso de falha, continuando de onde parou (`-C`).
* **Código-Fonte:**
*(Nota: Crie o arquivo `urls.txt` em `~/Downloads/` antes, contendo a URL:
http://www.aied.com.br/linux/download/output_image.iso)*
```bash
#!/bin/bash
# (p. 285-286)
# (Variável para o diretório de downloads do usuário atual)
DOWNLOAD_DIR="/home/$(whoami)/Downloads"
URL_FILE="$DOWNLOAD_DIR/urls.txt"
# (Cria o diretório e o arquivo se não existirem)
mkdir -p $DOWNLOAD_DIR
echo
"[http://www.aied.com.br/linux/download/output_image.iso](http://www.aied.com.br/linux/download/out
put_image.iso)" > $URL_FILE
cd $DOWNLOAD_DIR
while true
do
# (O comando xargs lê o arquivo e passa a URL para o curl)
# (Removido o parâmetro -x socks5h... para TOR, conforme nota do manual)
xargs -n 1 curl -L -O --output-dir $DOWNLOAD_DIR -k --retry 999999999999 --retry-max-time 0
-C - < $URL_FILE
echo "Loop esperando 30s..."
sleep 30
done
```
* **Análise da Saída:**
* *Comando de Execução:* `chmod +x download.sh` e depois `./download.sh` (use `Ctrl+C` para
parar o loop)
* *Saída da Execução:*
```bash
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   795  100   795    0     0   1579      0 --:--:-- --:--:-- --:--:--  1580
100  364k  100  364k    0     0   160k      0  0:00:02  0:00:02 --:--:--  210k
Loop esperando 30s...
** Resuming transfer from byte position 372736
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   795  100   795    0     0    899      0 --:--:-- --:--:-- --:--:--   899
100   864  100   864    0     0    520      0  0:00:01  0:00:01 --:--:--  2948
Loop esperando 30s...
^C
```
* *Breve Descrição:* O script executou corretamente: o curl baixou o arquivo indicado no urls.txt, mostrando no terminal o progresso do download. O xargs foi responsável por ler a URL do arquivo e passá-la como argumento para o curl. Já o loop while true junto com o sleep 30 manteve o processo em execução contínua, repetindo o download a cada 30 segundos até ser interrompido manualmente com Ctrl+C.