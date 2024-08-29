# Entrega 4



## Problemas com RAM

Apesar do barramento **instruction_master** e **data_master** separados o programa pode não rodar se os barramentos estiverem separados.

Ao adicionar uma segunda maneira podem ocorrer dois problemas ao tentar executar programas no Nios:
  1. Erro ao baixar elf
  2. Elf baixado com sucesso porem programa não faz nada

### Solução Parte 1 (Platform Designer):
1. Adicionar uma segunda memoria RAM
2. Alterar a primeira memoria para tipo ROM
3. Conectar os dois barramentos em ambas memória
4. Gerar novamente os endereços dos periféricos


![image](https://github.com/user-attachments/assets/f596e714-50d3-435b-a7d9-03d9d8223a5c)

### Solução Parte 2 (Linker):

1. No eclipse entre em BSP editor
2. Abra a aba Linker Script
3. Na seção **Linker memory Regions** verifique se as memórias foram reconhecidas, caso contrario clique em restore default.
4. Na seção **Linker sections Regions** clique em restore defaults.
5. Verifique se **apenas o .text** esta na memoria **ROM** (como na imagem abaixo), caso contrario altere manualmente mantendo apenas o .text  na ROM.
![image](https://github.com/user-attachments/assets/fbaf73da-0ab3-4d38-89e3-e27b0a766f04)

