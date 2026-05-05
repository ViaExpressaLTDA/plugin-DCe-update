# Plugin DCe Update

Repositorio publico usado apenas como canal de distribuicao do Plugin Certificados A1.

Este repositorio nao deve receber codigo fonte privado. Ele recebe releases com:

```text
PluginCertificadosA1.exe
PluginCertificadosA1Updater.exe
version.json
```

O plugin instalado consulta sempre:

```text
https://github.com/ViaExpressaLTDA/plugin-DCe-update/releases/latest/download/version.json
```

O arquivo `version.json` e os executaveis sao publicados automaticamente pelo workflow do repositorio privado `ViaExpressaLTDA/plugin-DCe`.

