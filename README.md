# TNK Mobile — Releases

Canal público de download do APK do app **TNK Mobile** (força de vendas do Master Key),
publicado em **https://mobile.tnksystem.com.br/** (GitHub Pages deste repositório).

A página busca a release marcada como *latest* (API pública do GitHub) e o botão
**Baixar aplicativo** aponta para o `.apk` anexado a ela. Serve para a **primeira
instalação**: depois disso o app se atualiza pelo servidor TNK Mobile da loja
(`app\mk_sync.apk` + `app\versao.json` na pasta do servidor), com bloqueio até atualizar.

O código-fonte não fica aqui.

## Como publicar uma nova versão

1. Gere o APK no projeto (`flutter build apk --release`) e confira a assinatura
   (SHA256 `B4:8C:E2:CE…AA:8C:85`) — a mesma chave de sempre, senão o Android não instala
   por cima.
2. Crie a release com a tag `v<versão>` (a mesma do `pubspec.yaml`, sem o `+build`)
   e anexe **um** arquivo `.apk`:

   ```bash
   gh release create v0.23.1 tnk-mobile-0.23.1.apk -R tnksystem/tnk-mobile-releases \
     --title "TNK Mobile 0.23.1" --notes "- novidade 1
   - novidade 2"
   ```

## Instalador do servidor

A seção "Servidor da loja" da página pega sozinha a release `servidor-vX.Y.Z` de maior
versão que tenha um `.exe` (pula rascunho, pré-release e título com "piloto"):

```bash
gh release create servidor-vX.Y.Z TNK-Mobile-Instalacao-X.Y.Z.exe -R tnksystem/tnk-mobile-releases \
  --latest=false --title "TNK Mobile Servidor X.Y.Z" --notes "Instalador do servidor (Windows)."
```

Sem `--latest=false` o botão do aplicativo deixa de achar o APK.

## Regras

- A página mostra a versão do **título** da release (a do cliente, ex.: `TNK Mobile 1.0`), não a da tag (numeração interna).

- Uma release = um `.apk`. A mais recente (não rascunho / não pré-release) é a que a página mostra.
- As notas da release (linhas com `-`) aparecem em "Novidades desta versão".
- Não publique aqui `appsettings.json` nem nada com senha.
