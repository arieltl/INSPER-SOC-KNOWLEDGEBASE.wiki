# Entrega 4



## Problemas com RAM

Apesar do **instruction_master** e **data_master** serem barramentos diferentes o programa pode não rodar se o barramentos **s1** da OnChip Memory não estiver conectado a ambos barramentos.

Ao adicionar uma segunda OnChip Memory, para separar RAM de ROM, pode ocorrer dois problemas ao tentar executar programas no Nios II:
  1. Erro ao baixar o ELF
  2. ELF baixado com sucesso porém o programa não faz nada

### Solução Parte 1 (Platform Designer):
1. Adicionar uma segunda OnChip Memory (RAM)
2. Alterar a primeira OnChip Memory para tipo ROM
3. Conectar os dois barramentos em ambas memórias
4. Gerar novamente os endereços dos periféricos

![image](https://github.com/user-attachments/assets/f596e714-50d3-435b-a7d9-03d9d8223a5c)

### Solução Parte 2 (Linker):

1. No eclipse entre em BSP Editor
2. Abra a aba Linker Script
3. Na seção **Linker Memory Regions** verifique se as memórias foram reconhecidas, caso contrario clique em restore default.
4. Na seção **Linker Sections Regions** clique em restore defaults.
5. Verifique se **apenas o .text** esta na memória **ROM** (como na imagem abaixo), caso contrario altere manualmente mantendo apenas o .text  na ROM.
![image](https://github.com/user-attachments/assets/fbaf73da-0ab3-4d38-89e3-e27b0a766f04)

