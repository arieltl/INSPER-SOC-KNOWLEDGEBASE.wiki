# Como compilar o kernel e o buildroot

Para compilar o kernel e o buildroot sem erros é necessário dependências de sistema antigas e uma versão do GCC <= 9.x.x . Por isso, seria necessário usar o Ubuntu 20.04, que possui as versões corretas. Porém, ao invés de criar uma VM ou usar a NUC é possível baixar o [distrobox](https://distrobox.it), um aplicativo que utiliza containers para simular distros de Linux.

Depois de baixa-lo crie um container com Ubuntu 20.04 e entre nele.


```bash
distrobox create -i ubuntu:20.04
distrobox enter ubuntu:20.04
```

Além disso será necessário baixar alguns pacotes

```bash
sudo apt update
sudo apt install build-essential
sudo apt install libncurses5-dev
```

Depois basta seguir o tutorial no site.

# Possíveis problemas

1. Siga apenas, repetindo **APENAS**, as instruções escritas de configuração de compilação do buildroot.

2. Verifique suas variáveis de ambiente. Se possuir LD_LIBRARY_PATH configurado no seu shell (.bashrc, .zshrc, etc), remova temporariamente antes de compilar usando:

```bash
unset LD_LIBRARY_PATH
```

Além disso é provável que a variável ARM_GCC não esteja definida. Procure o path para seu GCC_Linaro e use o mesmo path para a variável ARM_GCC. É extremamente provável, repito **EXTREMAMENTE PROVÁVEL**,  que o exemplo de path no site esteja errado. Portanto verifique que você esteja usando a versão baixada em sua maquina.

3. Como deve ser a estrutura do diretório do overlay:

```bash
rootfs_overlay/
├── etc/
│   └── init.d/
│       └── <Script do init.d>


```