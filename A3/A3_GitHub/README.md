# A3 — Controle de reservatório com duas bombas

## Demonstração

- [Programa Ladder no Rungs Studio](https://studio.rungs.dev/zGzuG3AZ)
- [Simulador visual com Ladder](simulador/index.html): baixar e abrir no navegador.
- [IHM alternativa](simulador/IHM_Tanque_A3.html): baixar e abrir no navegador.
- [Relatório (versão atualizada)](documentacao/Relatorio_A3_Controle_Tanque_ATUALIZADO.pdf)
- [Apresentação (versão atualizada)](apresentacao/Apresentacao_A3_Tanque.pptx)
- Material de apoio da apresentação: [apoio_apresentacao/](apoio_apresentacao/)
- Versões anteriores do relatório e da apresentação ficam em `versao_anterior/`

Os simuladores HTML executam um interpretador local da lógica Ladder; não são sincronizados com o Rungs Studio. A publicação pelo GitHub Pages ainda precisa ser habilitada.

## Documentação original

# A3 — Controle de tanque com duas bombas

Abra `ladder/Controle_Tanque_Final.rungs` no simulador e execute a matriz em `testes/`. A versão final ainda não foi compilada no CLP online. Os testes Python são auxiliares. O limite de 250 scans não é um TON. Preencha nomes e RAs no relatório e slides. Capturas históricas não validam a revisão.

Execute `python -m unittest discover -s testes -p "testes_*.py" -v` na raiz.


Atualização 25/11/2026: T06 aprovado no simulador (scan 53 → 54). Consulte o apêndice C e EV08/EV09. A afirmação anterior de ausência de validação deve ser lida como histórica. Demais cenários não foram reclassificados nesta revisão.


## Nova alternativa de demonstração: Modbus TCP

Veja [`integracao_modbus/LEIA_PRIMEIRO.md`](integracao_modbus/LEIA_PRIMEIRO.md).

- **Simulador HTML independente**: `simulador/index.html`, preservado e sem instalações.
- **CLP virtual Python com servidor Modbus TCP real**: execute `integracao_modbus/INICIAR_LOCAL.bat` (Python 3). Teste de protocolo local aprovado.
- **OpenPLC externo (experimental)**: `integracao_modbus/Tanque_A3_OpenPLC.st` + `INICIAR_OPENPLC.bat`. Requer compilação e testes no Windows; ainda não validado no OpenPLC.

O arquivo `.rungs` original está preservado em `ladder/`. Os dois simuladores não se conectam ao Rungs Studio em tempo real.
