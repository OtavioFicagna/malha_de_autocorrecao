# Malhas de Autocorreção Guiadas por Mutação: Geração Agêntica de Testees com Governança Contínua no Analicci

## Informações:

- **Título do trabalho:** Malhas de Autocorreção Guiadas por Mutação: Geração Agêntica de Testes com Governança Contínua no Analicci.
- **Grupo:** Otávio Augusto Ficagna (195749) e Henrique Link Poerschke (179791).
- **Modalidade:** A - Trabalho Prático
- **Estágios do SDLC:** Test (Testes & Qualidade) e Deploy (Implantação & Governança)
- **Link para o repositório (o link também consta no artigo):** https://github.com/OtavioFicagna/malha_de_autocorrecao

## Descrição:

Esse repositório contém os códigos desenvolvidos e que foram disponibilizados durante a escrita do artigo **"Malhas de Autocorreção Guiadas por Mutação: Geração Agêntica de Testees com Governança Contínua no Analicci"**. O texto do artigo pode ser encontrado em [Artigo em PDF](Malhas_de_Autocorrecao.pdf).

## O que é cada arquivo:

- [Agente - test-writer](test-writer.md): Agente respoonsável por escrever os testes.
- [Skill - mutation-loop](SKILL.md): Skill utilzada para operar a malha de autocorreção e o agente `test-writer`.
- [Baseline](baseline.json): Exemplo do arquivo responsável por armazenar o versionamento dos escores utilizado pelo CI.
- [Equivalentes](equivalentes.json): Exemplo de arquivo contendo os mutantes considerados como equivalentes pela `mutation-loop` e que necessitam de verificação humana.
- [CI](tests.yaml): Contém o CI completo que realiza a execução dos testes podendo bloquear um `pull-request` caso o escore seja depreciado.

## Observações:

Conforme é apresentado no artigo as implementações ocorreram sobre o software Analicci, um sistema com funcionamento em produção e de propriedade da HOLD Tecnologia, dessa forma apenas uma parte pequena da implementação foi disponibilizada no repositório público. Caso sejá necessário, as demais partes podem ser solicitadas pelo professor e serão apresentadas pelos alunos em ambiente privado.
