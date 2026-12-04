# PROJETO APLICADO I - SCHULZ S.A.
## Entrega 05: Ficha Técnica do Pitch, Vídeo Demonstrativo e Encerramento

**Empresa Parceira:** Schulz S.A. (Laboratório de Metrologia)  
**Professores Orientadores:** Prof. MSc. Hugo Menezes Barra e Prof. Rodrigo Losina  
**Repositório Oficial (GitHub):** [https://github.com/fabianodalmolin/projeto-aplicado-schulz.git)](https://github.com/fabianodalmolin/projeto-aplicado-schulz.git) 
---

### 1. Link Validado do Vídeo Demonstrativo
* **URL Oficial (YouTube - Não Listado):** [https://www.youtube.com/watch?v=6WUxPU8IvzE)
* **Formato:** Gravação de tela demonstrando a apresentação executiva, o repositório GitHub e o funcionamento ao vivo do executável (`Schulz_Calibracao.exe`).

---

### 2. Divisão de Papéis e Contribuições da Equipe
* **Fabiano Dalmolin:** Desenvolvimento completo da aplicação em Python (POO, limpeza de dados ETL e interface gráfica), modelagem do banco SQLite, empacotamento do executável (`Schulz_Calibracao.exe`), organização do GitHub e apresentação/gravação do vídeo demonstrativo.
* **Felipe Sancho:** Levantamento de requisitos operacionais junto ao cenário da Schulz S.A., definição das regras de tolerância metrológica (regra dos 100% e margem `1e-7`) e elaboração da massa de dados de teste.
* **Kauan Ramalho:** Estruturação visual da apresentação executiva (`09_pitch_schulz.pdf`), revisão do manual operacional do usuário e validação final dos cenários aprovado e reprovado.
* **Gabriel Araldi:** Apoio inicial na leitura do desafio e revisão ortográfica dos documentos das primeiras entregas.
* **Roberto Garcia:** Apoio inicial no levantamento de informações gerais sobre rastreabilidade ISO 9001.


---

### 3. Estrutura e Roteiro do Vídeo (5 Etapas)
1. **Abertura e Contexto do Problema (Slides 01 a 04):** Apresentação da equipe e exposição dos gargalos atuais do laboratório da Schulz (planilhas dispersas, conferência visual manual, falhas de digitação e riscos em auditorias ISO 9001).
2. **Arquitetura e Repositório (Slides 05 a 08 + GitHub):** Explicação do fluxo de ponta a ponta (ETL), higienização de strings (`.strip().upper()`), conversão numérica (vírgula para ponto), banco SQLite normalizado (padrão DAO com chaves estrangeiras ativas) e navegação pelo código-fonte no GitHub.
3. **Execução ao Vivo do Aplicativo:** Inicialização direta do arquivo autônomo `Schulz_Calibracao.exe` no Windows, comprovando independência de ambiente de desenvolvimento.
4. **Ingestão de Dados Sujos e Persistência:** Demonstração da planilha `dados_schulz_brutos.csv` com espaços extras e vírgulas decimais, seguida da importação automatizada e criação/gravação no banco `metrologia_schulz.db`.
5. **Emissão de Certificados e Encerramento (Slides 09 a 11):** Comprovação prática da **Regra dos 100%** no equipamento `MMC-01-ZEISS` (`REPROVADO`) e da **Margem de Tolerância `1e-7`** no `PAQ-2026-01` (`APROVADO PARA USO`), exportação do laudo em `.TXT` e apresentação dos ganhos e evoluções futuras (PDF timbrado e integração ERP).
