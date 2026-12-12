# ANGRecompAndroid

## Critérios de release

### Releases alpha

- Gere e verifique uma build Release para `arm64-v8a`. Confirme que o `versionCode` avançou e que a assinatura permite atualizar a versão anterior preservando a instalação.
- Execute os testes existentes relevantes e confirme que foram aprovados.
- Faça um teste básico no Galaxy A54 ou informe explicitamente se o teste não pôde ser feito.
- Documente as limitações conhecidas de desempenho, áudio e compatibilidade.
- Confira que o repositório e o APK estão livres de ISOs, dados do jogo, saves e segredos.

### Versões estáveis

- Cumpra todos os critérios de alpha.
- Confirme a ausência de falhas críticas e perda de dados. Valide a importação e a exclusão dos dados do jogo, a inicialização e a preservação do progresso.
- Confirme que o desempenho e o áudio estão próximos do ritmo esperado em cenas representativas.
- Valide a versão no Galaxy A54 e em pelo menos um aparelho Snapdragon.

### Evidências e publicação

- Toda afirmação de compatibilidade ou ganho de desempenho deve indicar o aparelho, a cena, a versão do APK e o método de medição. Um benchmark de PC pode apoiar a investigação. A comprovação de ganho no Android exige medição no aparelho.
- Registre cada mudança em um commit próprio. Envie primeiro os commits do submódulo PS2Recomp. Depois atualize o ponteiro do submódulo e envie o commit do ANGRecompAndroid.
- Aponte a tag e a release para o commit verificado do ANGRecompAndroid. Anexe o APK testado e informe seu SHA-256 na release.

## Política de versionamento

- Use `MAJOR.MINOR.PATCH[-prerelease.N]`.
- Aumente `MINOR` ao iniciar um novo marco com funcionalidades novas. Aumente `PATCH` para correções e otimizações compatíveis após uma versão estável. Aumente `MAJOR` quando uma mudança incompatível afetar saves, dados ou instalações existentes.
- Use `alpha.N` para versões de teste incompletas do mesmo alvo de versão. Avance `N` a cada novo APK publicado para esse alvo. Depois de `0.1.0-alpha.2`, o próximo pré-lançamento do mesmo alvo é `0.1.0-alpha.3`.
- Use `beta.N` quando o escopo de funcionalidades estiver completo e precisar de validação mais ampla. Use `rc.N` quando a versão estiver pronta para lançamento e restarem apenas correções de bloqueadores. Remova o sufixo na versão estável.
- Na série `0.x`, inicie um novo marco em `0.MINOR.0-alpha.1`. Depois de `0.1.0-alpha.2`, um novo marco começa em `0.2.0-alpha.1`.
- Aumente o `versionCode` monotonamente para cada APK distribuído, inclusive builds de teste. Use sempre um valor inédito acima de todos os anteriores. O número é independente de `MAJOR`, `MINOR` e `PATCH`.
- Use como tag da release o `versionName` prefixado por `v`. Para `0.1.0-alpha.3`, a tag é `v0.1.0-alpha.3`.
- Reserve tags e releases públicas para versões publicadas. Builds locais de teste ficam sem tag e sem release.
