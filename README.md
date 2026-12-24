# GTA V Enhanced — Correção do Erro 17 (PT-BR)

Correção não oficial para o erro 17 apresentado ao iniciar o **GTA V Enhanced em modo offline com o idioma português brasileiro**.

## 🔍 Causa do problema

Durante a inicialização offline, o Social Club tenta carregar a página `pt-PT/index.html`. Entretanto, o arquivo original `overlay.pak` contém apenas os recursos correspondentes ao idioma `pt-BR`.

Essa inconsistência provoca a falha de carregamento da interface do Social Club, resultando no erro 17.

## 🛠️ O que foi corrigido?

- Adicionados os recursos brasileiros ao diretório interno `pt-PT`.
- Preservados todos os arquivos originais do pacote.
- Mantida a interface e as legendas em português brasileiro.
- Nenhuma alteração nos executáveis ou mecanismos de autenticação do jogo.

## 📦 Instalação

1. Feche completamente o GTA V e o Rockstar Games Launcher.
2. Acesse `C:\Program Files\Rockstar Games\Social Club`.
3. Faça um backup do arquivo original `overlay.pak`.
4. Baixe o arquivo disponibilizado nesta release e substitua o original.
5. Inicie o jogo normalmente em modo offline ou utilize os argumentos de inicialização `-scofflineonly -uilanguage portuguese`.

## ✅ Compatibilidade testada

- GTA V Enhanced — Steam
- Rockstar Games Launcher: 1.0.111.3202
- Social Club: 2.4.0.319
- Idioma: Português brasileiro (PT-BR)

## ⚠️ Avisos

- Esta é uma correção não oficial, destinada ao modo campanha.
- A correção resolve especificamente o erro 17 associado à falha de localização da interface offline.
- Atualizações do Rockstar Games Launcher poderão sobrescrever o arquivo modificado.
- Recomenda-se restaurar o arquivo original antes de acessar o GTA Online.

---

Desenvolvido a partir da análise dos logs do Social Club e da investigação dos recursos presentes no arquivo `overlay.pak`.

---

Releases: [overlay.pak](https://github.com/erielrj/overlay.pak/releases)
