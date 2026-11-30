# Malhas de Autocorreção Guiadas por Mutação: Geração Agêntica de Testees com Governança Contínua no Analicci

## Descrição:

Esse repositório contém os códigos desenvolvidos e que foram disponibilizados durante a escrita do artigo **"Malhas de Autocorreção Guiadas por Mutação: Geração Agêntica de Testees com Governança Contínua no Analicci"**. O texto do artigo pode ser encontrado em [Artigo em PDF](Malhas_de_Autocorrecao.pdf).

## O que é cada arquivo:

- [Agente - test-writer](test-writer.md): Agente respoonsável por escrever os testes.
- [Skill - mutation-loop](SKILL.md): Skill utilzada para operar a malha de autocorreção e o agente `test-writer`.
- [Baseline](baseline.json): Exemplo do arquivo responsável por armazenar o versionamento dos escores utilizado pelo CI.
- [Equivalentes](equivalentes.json): Exemplo de arquivo contendo os mutantes considerados como equivalentes pela `mutation-loop` e que necessitam de verificação humana.
- [CI](tests.yaml): Contém o CI completo que realiza a execução dos testes podendo bloquear um `pull-request` caso o escore seja depreciado.
