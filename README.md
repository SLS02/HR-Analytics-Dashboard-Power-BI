# 📊 HR Analytics Dashboard – Power BI 

## 📌 Descrição do Projeto

Este projeto foi desenvolvido como parte da minha preparação para uma posição de **Analista de Dados/BI**. O objetivo foi construir um dashboard de RH completo, transformando dados brutos de colaboradores em insights acionáveis sobre:

- Engagement
- Satisfação
- Work-life balance
- Turnover (desligamentos)

Foram aplicadas boas práticas de visualização, modelagem de dados e criação de medidas/colunas calculadas.

---

## 🛠️ Ferramentas Utilizadas

- Power BI
- DAX (medidas e colunas calculadas)
- GitHub (versionamento do projeto)

---

## ✅ Principais Entregáveis

### 1. Métricas Principais (Cards)
- Número de participantes na pesquisa
- Engagement médio
- Satisfação média
- Work-life balance médio
- Filtro por **Status do Colaborador** (Ativo, Futuro, Licença, Desligado, etc.)

### 2. Engagement por Departamento
- Gráfico de barras com a média de engagement por departamento
- Página dedicada com filtro global

### 3. Satisfação por Departamento
- Gráfico de barras com % de satisfação por departamento

### 4. Tendência de Work-Life Balance (Mensal)
- Gráfico de linha com evolução mensal
- **Pergunta respondida:**  
  - O work-life balance do departamento *Admin Offices* é estável?  
  - Mês menos equilibrado: **Janeiro de 2023**

### 5. Colunas Calculadas
- `IsActive` → 1 se status = “Active”, 0 caso contrário
- `TenureYears` → tempo de casa em anos
- `Age` → idade do colaborador

### 6. Medida DAX
- `% AverageSatisfaction` → média da satisfação em percentagem

### 7. Dinâmica de Desligamentos
- Gráfico de barras/linha com número de desligamentos por mês

---

## 📈 Exemplo de Insights Obtidos

| Departamento | Engagement | Satisfação |
|--------------|------------|-------------|
| Executive Office | 3.38 | 62% |
| Sales | 3.00 | 63% |
| Software Engineering | 3.00 | 62% |
| Admin Offices | 3.00 | 60% |

- O **work-life balance** variou entre 3.2 e 3.8, com pico negativo em **Janeiro de 2023**.
- Os desligamentos aumentaram de 99 (Set/2022) para 140 (Jan/2023), sugerindo possível insatisfação pós-avaliação anual.

---

## 🖼️ Screenshots (exemplo)
<img width="1990" height="886" alt="Captura de ecrã 2026-04-20 161232" src="https://github.com/user-attachments/assets/92221872-eb2c-4dfd-8de9-ac767c05cedd" />
<img width="1984" height="900" alt="Captura de ecrã 2026-04-20 161058" src="https://github.com/user-attachments/assets/661f68d4-d036-4756-a100-0469ffd4217d" />
<img width="1995" height="1121" alt="Captura de ecrã 2026-04-20 160906" src="https://github.com/user-attachments/assets/501c7f48-cd38-4677-8242-e2b96f5592f1" />
<img width="1987" height="1116" alt="Captura de ecrã 2026-04-20 155831" src="https://github.com/user-attachments/assets/921e247d-d043-48e2-82bf-ea71c7795b2c" />
<img width="1982" height="1112" alt="Captura de ecrã 2026-04-20 161643" src="https://github.com/user-attachments/assets/c5cfcdd4-71e2-4540-985e-7cc8a8ea49dd" />

