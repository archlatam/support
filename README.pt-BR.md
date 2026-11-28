# Suporte do ArchLatam

[Español](README.md) · [English](README.en.md) · **Português (BR)**

Aqui são reportados os problemas do **Core Linux** (a ISO baseada no Arch da comunidade ArchLatam) e explicadas as regras para conviver e pedir ajuda no projeto.

## Onde pedir ajuda

| Preciso… | Vá para… |
| --- | --- |
| Instalar, gravar o pendrive, testar em uma máquina virtual | [A wiki](https://archlatam.github.io/wiki/pt-br/) |
| Reportar um bug da ISO, do instalador ou do app de boas-vindas | [Abrir um issue](https://github.com/archlatam/support/issues/new/choose) |
| Fazer uma pergunta geral ou falar com a comunidade | [Discord](https://discord.gg/4r8AmxSB2B) |
| Baixar a ISO | [archlatam.github.io](https://archlatam.github.io/) |

## Antes de abrir um issue

1. Pesquise na [wiki](https://archlatam.github.io/wiki/pt-br/) e nos [issues existentes](https://github.com/archlatam/support/issues?q=is%3Aissue): pode já estar resolvido.
2. Verifique se baixou a ISO corretamente (`sha256sum -c Core-AAAA.MM.DD-x86_64.iso.sha256` deve mostrar `OK`).
3. Use a última versão publicada do Core.

## Como reportar um problema

Um bom relato é resolvido mais rápido. Inclua:

- **Versão da ISO** (por exemplo `Core-2026.11.27`).
- **Se é sessão Live ou sistema já instalado**, e qual gerenciador de boot (GRUB ou Limine) e desktop (KDE Plasma ou GNOME) você usa.
- **O que você tentou fazer e qual erro viu.** Cole o erro como texto; uma captura de tela ajuda, mas não substitui.
- **Seu hardware**, se o problema parecer de drivers (GPU, Wi‑Fi), por exemplo a saída de `lspci -nn`.
- **Versão do sistema e do kernel**:

```bash
cat /etc/os-release && uname -r
```

Se o instalador falhar, execute `calamares` em um terminal e copie o erro.

> **Segurança.** Se encontrar uma vulnerabilidade, não a publique em um issue aberto: avise a moderação por mensagem privada no [Discord](https://discord.gg/4r8AmxSB2B).

## Política da comunidade

O ArchLatam reúne pessoas de vários países, níveis e gostos. Estas regras valem para os issues, o Discord e qualquer espaço do projeto.

### Respeito acima de tudo

Todos são tratados com respeito. Não são admitidos insultos, assédio, discriminação, ameaças nem spam.

### Idiomas

Você pode escrever em **espanhol, inglês ou português**. Se não entender uma mensagem, peça uma explicação; não a use para zombar nem para silenciar ninguém.

### Pedir e dar ajuda

- Ninguém nasce sabendo: perguntas de iniciantes são bem-vindas.
- Quem responde faz isso voluntariamente. Agradeça e conte se funcionou.
- Não exija respostas nem repita a mesma mensagem em vários canais.
- Uma pergunta, um assunto: abra um issue por problema.

### Conteúdo

- Não publique senhas, chaves, tokens nem dados pessoais (seus ou de outras pessoas). Revise os logs antes de colar.
- Não é permitido publicidade, venda nem conteúdo ilegal, nem links para software pirata.
- Respeite as licenças dos projetos de software livre que usamos.

### Moderação

A equipe pode editar ou apagar mensagens, fechar issues, advertir e, se necessário, remover quem descumprir estas regras, explicando o motivo sempre que possível.

Para reportar uma conduta, envie mensagem privada à moderação no [Discord](https://discord.gg/4r8AmxSB2B).

## Contribuir

Correções na wiki e no site são bem-vindas: cada página da [wiki](https://archlatam.github.io/wiki/pt-br/) tem um link para editá-la no GitHub.
