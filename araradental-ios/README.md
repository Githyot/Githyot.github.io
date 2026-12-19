# Araradental para iPhone (fonte FlareStore / AltStore / SideStore)

Cole este endereço em **FlareStore → Repos → Add Repository**:

```
https://raw.githubusercontent.com/Githyot/Githyot.github.io/claude/project-thread-u7jdyu/araradental-ios/apps.json
```

- `apps.json`: fonte no formato AltStore (lida também pelo FlareStore e SideStore).
- `ipa/Araradental-vN.ipa`: os .ipa, um por versão (mesma numeração vN dos zips do Windows).
- Nova versão: copie o `.ipa` para `ipa/`, ponha a versão no topo de `versions` e atualize os campos `version`, `versionDate`, `downloadURL` e `size` do app. O workflow publica também um lançamento `araradental-ios-vN` com o .ipa.
