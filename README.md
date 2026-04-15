# Trabalho 1 - Organização de Computadores B (2026/1)

Este repositório contém o desenvolvimento do primeiro trabalho prático da disciplina INF01113 - Organização de Computadores B, na UFRGS.

## Grupo 5
- Gustavo Machado Silva
- Lucas Gomes de Souza
- Yasmin Agnes Simão
- Tiago dos Santos Closs

## Objetivo
Implementar um conjunto de instruções do RISC-V nas três organizações disponibilizadas (Monociclo, Multiciclo e Pipeline) utilizando o simulador Logisim.

## Instruções do Grupo 5
Conforme o edital, as instruções designadas ao Grupo 5 são:

- **Jump:** `JAL`
- **Branch:** `BLT`
- **Load:** `LHU`
- **Arit/Log:** `SRA`
- **Arit/Log com Imediato:** `ORI`

---

## Checklist de Implementação

### 1. RISC-V Monociclo
- [x] Implementar `JAL`
- [x] Implementar `BLT`
- [ ] Implementar `LHU`
- [x] Implementar `SRA`
- [x] Implementar `ORI`
- [ ] Validar funcionamento (instruções novas + antigas)

### 2. RISC-V Multiciclo
- [x] Implementar `JAL`
- [x] Implementar `BLT`
- [ ] Implementar `LHU`
- [x] Implementar `SRA`
- [x] Implementar `ORI`
- [ ] Desenhar Diagrama de Estados (para o relatório)
- [ ] Validar funcionamento (instruções novas + antigas)

### 3. RISC-V Pipeline
- [x] Implementar `JAL`
- [x] Implementar `BLT`
- [ ] Implementar `LHU`
- [x] Implementar `SRA`
- [x] Implementar `ORI`
- [ ] Tratar Hazards (se necessário para as novas instruções)
- [ ] Validar funcionamento (instruções novas + antigas)

### 4. Relatório e Entrega
- [ ] Descrição das modificações no bloco operativo
- [ ] Especificação dos bits de controle adicionados
- [ ] Diagrama de estados (Multiciclo)
- [ ] Revisão final e envio no Moodle (Prazo: 15/04/2026)

---

## Como usar
Os arquivos `.circ` estão localizados na pasta `riscv_logisim/`.
Para rodar o simulador:
1. Abra o arquivo `logisim-generic-2.7.1.jar` na pasta `logisim/`.
2. Carregue um dos arquivos `.circ` do projeto.
