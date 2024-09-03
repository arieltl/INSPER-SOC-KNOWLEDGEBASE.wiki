# Tutorial de Download e Instalação (Linux / Ubuntu)

## Como Baixar:
Acesse o site da Intel, para baixar o Quartus 23.1.1 Lite:

[Quartus 23.1.1](https://www.intel.com/content/www/us/en/software-kit/825277/intel-quartus-prime-lite-edition-design-software-version-23-1-1-for-linux.html)

[Caso o link de cima não funcione utilize este](https://www.intel.com/content/www/us/en/products/details/fpga/development-tools/quartus-prime/resource.html)


Garanta que a versão seja a 23.1.1

![Screenshot from 2024-09-03 18-04-49](https://github.com/user-attachments/assets/8e9504cb-dc3a-472d-8335-d19c3f41a4eb)

Depois clique em Arquivos Individuais

![Screenshot from 2024-09-03 19-22-36](https://github.com/user-attachments/assets/78f4f4f5-3f01-4a39-96df-1e2f75dd57cb)

E baixe estes dois arquivos

![Screenshot from 2024-09-03 18-08-26](https://github.com/user-attachments/assets/ad21a2bb-1fc5-4a36-a368-bd854dc696dd)

![Screenshot from 2024-09-03 18-09-22](https://github.com/user-attachments/assets/318e28cd-d32a-4250-9a22-f3afb1c0191d)


## Como Instalar:

Acesse o terminal e rode os comandos abaixo

```bash
cd ~
mkdir temp
mv Downloads/QuartusLiteSetup-23.1std.1.993-linux.run temp/
mv Downloads/cyclonev-23.1std.1.993.qdz temp/
cd temp
chmod +x QuartusLiteSetup-23.1std.1.993-linux.run
./QuartusLiteSetup-23.1std.1.993-linux.run
```

Garanta que esteja instalando os arquivos certos

![Screenshot from 2024-09-03 18-31-40](https://github.com/user-attachments/assets/ae03e641-2f3f-4f7c-958a-7b1a5148caf3)

Prossiga com a instalação até o final

Após instalar o Quartus rode estes comandos para deletar os arquivos de downloads
```bash
cd ~
rm -rf temp 
```

### Como Instalar o Eclipse:

Acesse o link
[Eclipse](https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/mars/2/eclipse-cpp-mars-2-linux-gtk-x86_64.tar.gz)

Ele deve baixar um arquivo comprimido com o eclipse

Em seguida extraia o tar.gz

![Screenshot from 2024-09-03 18-44-35](https://github.com/user-attachments/assets/a3f5a87b-289e-42b7-b181-0f375ccf0fb8)

Mova o diretório eclipse para dentro de  ~/intelFPGA_lite/23.1std/nios2eds/bin

![Screenshot from 2024-09-03 19-43-14](https://github.com/user-attachments/assets/32e57017-c7e9-45fb-9f26-d07c329c17b8)

Depois renomeie a pasta eclipse para eclipse_nios2

![rename_eclipse](https://github.com/user-attachments/assets/c10c11b3-c03d-4c9b-829c-ebbeed8ad169)

Em seguida extraia o eclipse_nios2_plugins.tar.gz

E faça o merge do diretório dentro do arquivo comprimido, com o diretório eclipse_nios2

![Screenshot from 2024-09-03 18-56-45](https://github.com/user-attachments/assets/5d7b5f16-1d92-48e2-bec7-062de4409564)

## Para evitar o bug de lentidão no Eclipse

Edite o eclipse.ini que está dentro do diretório do eclipse_nios2, faça a busca pelo nome do arquivo e adicione duas linhas antes da linha que contém a opção –launcher.appendVmargs, conforme mostrado abaixo:
``` bash
--launcher.GTK_version
2
```
