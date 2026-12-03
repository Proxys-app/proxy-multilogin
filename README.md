[![proxys.app: Proxy Móvel brasileiro dedicado](assets/banner.png)](https://proxys.app)

# Proxy no Multilogin: configuração do Proxy Móvel brasileiro (proxys.app)

[English](README.en.md)

Guia prático de configuração de proxy no Multilogin: onde entram host, porta, usuário e senha, como validar o IP antes de abrir o perfil e os erros mais comuns.

Roteiro rápido abaixo. O passo a passo completo, com explicações e o que conferir em cada etapa, está no guia: **[Proxy Móvel no Multilogin: passo a passo](https://proxys.app/blog/proxy-no-multilogin)**.

Os dados do proxy (host, porta, usuário e senha) ficam em **Meu painel → Meus Proxies** depois de ativar o Proxy Móvel.

## O que você precisa em mãos

- As credenciais do seu Proxy Móvel: host, porta, usuário e senha (ficam em Meus Proxies, no painel).
- O protocolo contratado — SOCKS5 ou HTTP (dá pra alternar entre os dois no painel, sem custo).
- Um perfil novo no Multilogin (ou um existente que ainda não tenha proxy configurado).

## Configurando o proxy no perfil

- Tipo de conexão: escolha SOCKS5 ou HTTP, batendo com o protocolo do seu proxy.
- Endereço/host: o host do seu proxy (algo como seuproxy.proxys.host).
- Porta: a porta numérica informada junto com as credenciais.
- Usuário e senha: as credenciais de autenticação do proxy — não as da sua conta no painel.

## Erros comuns e como resolver

- Proxy check failed logo de cara: espaço extra copiado junto com host/usuário/senha, ou protocolo errado (perfil em SOCKS5 com proxy em modo HTTP, ou vice-versa).
- Funcionava e parou: o IP pode ter acabado de rotacionar — a troca leva alguns segundos pra estabilizar; teste de novo antes de mexer na configuração.
- Página pede verificação toda hora: confira se mais de um perfil não está usando o MESMO proxy — cada perfil que precisa de identidade própria pede um IP dedicado próprio.

## Planos

| Plano | Preço | Banda |
|---|---|---|
| Diário | R$ 24,99 | Ilimitada |
| Semanal | R$ 119,99 | Ilimitada |
| Mensal | R$ 349,99 | Ilimitada, com troca de IP sob demanda |
| Por GB | a partir de R$ 4,99 | Limitada ao total de GB contratado |

Pix ou cartão, liberação em minutos. Preços de dezembro de 2026; os atuais estão sempre em [proxys.app/planos](https://proxys.app/planos).

## Outros repositórios

- **Linguagens:** [Python](https://github.com/Proxys-app/proxy-api-python) · [Node.js](https://github.com/Proxys-app/proxy-api-node) · [PHP](https://github.com/Proxys-app/proxy-api-php) · [Go](https://github.com/Proxys-app/proxy-api-go) · [Java](https://github.com/Proxys-app/proxy-api-java) · [C#](https://github.com/Proxys-app/proxy-api-csharp) · [cURL](https://github.com/Proxys-app/proxy-api-curl)
- **Navegadores antidetect:** [AdsPower](https://github.com/Proxys-app/proxy-adspower) · [BitBrowser](https://github.com/Proxys-app/proxy-bitbrowser) · [DICloak](https://github.com/Proxys-app/proxy-dicloak) · [Dolphin Anty](https://github.com/Proxys-app/proxy-dolphin-anty) · [GeeLark](https://github.com/Proxys-app/proxy-geelark) · [GoLogin](https://github.com/Proxys-app/proxy-gologin) · [HideMyAcc](https://github.com/Proxys-app/proxy-hidemyacc) · [Incogniton](https://github.com/Proxys-app/proxy-incogniton) · [ixBrowser](https://github.com/Proxys-app/proxy-ixbrowser) · [Kameleo](https://github.com/Proxys-app/proxy-kameleo) · [Linken Sphere](https://github.com/Proxys-app/proxy-linken-sphere) · [MoreLogin](https://github.com/Proxys-app/proxy-morelogin) · [Multilogin](https://github.com/Proxys-app/proxy-multilogin) · [Octo Browser](https://github.com/Proxys-app/proxy-octo-browser) · [Undetectable](https://github.com/Proxys-app/proxy-undetectable) · [Vision Browser](https://github.com/Proxys-app/proxy-vision-browser) · [VMLogin](https://github.com/Proxys-app/proxy-vmlogin)
- **Todos os exemplos:** [api-examples](https://github.com/Proxys-app/api-examples)

## Suporte

[suporte@proxys.app](mailto:suporte@proxys.app) · [Telegram](https://t.me/proxysapp_suporte) · [proxys.app](https://proxys.app)

Licença MIT.

Multilogin é marca de seus respectivos donos; este repositório é um guia de configuração da proxys.app.
