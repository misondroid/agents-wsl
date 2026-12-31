# パッケージ一覧
基本的にパッケージ名をテキストファイルに追記すればいいように作ってあります。

## aptで入れるもの

<details open>

<summary>公式リポジトリから</summary>

[Dockerが使うパッケージ一覧](./apt.txt)
- sudo
- direnv
- build-essential
- procps
- curl
- file
- git
- gh
- wget
- zip
- docker.io
- ca-certificates
- gnupg
- libssl-dev
- libbz2-dev
- libffi-dev
- liblzma-dev 
- libreadline-dev
- libsqlite3-dev
- tk-dev
- locales

</details>

<details>
<summary>NodeSourceから</summary>
Dockerfile直書きです。

- Node.JS
  - Debian公式だとリリース時のLTSに固定されてしまうので、新しめのバージョンを入れられるようにNodeSource由来にしています。
- corepack
  - pnpm

</details>

## Homebrewで入れるもの

AIエージェントとかnpm番だとややこしくなりそうなものはHomeBrewで入れるようにしています。

<details>

<summary>パッケージ一覧</summary>

[Dockerが使う一覧](./brew.txt)
- cursor-cli
- codex
- claude-code
- antigravity-cli


</details>

## pyenvで入れるもの
パッケージ管理をuvでやったりpoetryでやったりそれぞれにお好みやプロジェクトの都合が各々あると思うので、「pyenvを入れてDebian公式のPython3より新しいものを使いたい」というニーズにお応えできるところまででとっめています。