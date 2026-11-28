# Galaxy J4 Core como guardião — resultado do teste

Teste feito em 27/11/2026 no aparelho `SM-J410G` (Galaxy J4 Core), conectado por
USB, com a rede das câmeras em `192.168.0.0/24`.

---

## Resultado em uma linha

O **gateway roda no J4** e serve as 3 câmeras — mas **o túnel do Cloudflare não
funcionou** dentro do Termux. Para o acesso de fora de casa ainda falta uma
peça (veja [Saída recomendada](#saída-recomendada)).

---

## O que funcionou

| Item | Situação |
|---|---|
| Termux (já instalado, v0.118.3) | ✅ |
| Upgrade dos 75 pacotes pendentes | ✅ |
| Node.js v26.13.1 | ✅ |
| ffmpeg 9.1 | ✅ |
| Gateway rodando (`server.js` + `relay.js`) | ✅ |
| As 3 câmeras ao vivo (modo `copy`) | ✅ |
| HLS servido pela rede local | ✅ |
| Consumo de RAM | ~75 MB (node 29 + 3× ffmpeg) |

O gateway respondendo na rede:

```
http://192.168.0.6:8080/api/cameras
  icsee            ao vivo
  yoosee-cozinha   ao vivo
  yoosee-sala      ao vivo
```

Memória do aparelho durante o uso: `879 MB` total, `328 MB` disponível. Coube.

---

## O que NÃO funcionou

**O túnel `cloudflared` no Termux.** Ele conecta ao Cloudflare e registra a
conexão, mas todo acesso à URL pública retorna **404** ou **530** — mesmo com um
servidor HTTP mínimo de teste (isolando o gateway).

Tentativas feitas, todas sem sucesso:

| Tentativa | Resultado |
|---|---|
| `cloudflared` direto | Falha de DNS: `/etc/resolv.conf` não existe no Android |
| `termux-chroot` (proot completo) | DNS ok, mas proot quebra (`assertion IS_IN_SYSENTER`) |
| `PROOT_NO_SECCOMP=1` + chroot | Conecta, mas 404/530 |
| `SSL_CERT_FILE` apontado | Resolveu o erro de certificado; 404 continuou |
| Origem por `127.0.0.1` e por `192.168.0.6` | 404 / 530 nos dois |
| `--protocol http2` em vez de quic | 404 |
| `--edge-ip-version 4` (forçar IPv4) | 404 |

O `server.js` continua servindo normalmente na rede durante todos esses testes —
o problema é exclusivamente o túnel.

---

## Por que falhou (hipóteses)

1. **Ambiente Android**: o `cloudflared` é um binário Go estático que espera um
   `/etc/resolv.conf` e capacidades que o Android não oferece a apps sem root.
   O `proot` contorna o DNS, mas mexe no `ptrace` — o log mostra o ICMP proxy
   desabilitado por falta de permissão.
2. **Quick tunnel instável**: os túneis sem conta na Cloudflare não têm garantia
   de disponibilidade (o próprio log avisa).
3. **Volume de testes**: vários túneis foram criados em poucos minutos, o que
   pode ter acionado limite da Cloudflare.

---

## Saída recomendada

Para o J4 funcionar como guardião, troque o Cloudflare Tunnel por **Tailscale**:

1. Instale o app **Tailscale** no J4 (Play Store) e entre com a mesma conta
2. Instale o Tailscale no celular que vai assistir (Redmi)
3. O J4 recebe um IP fixo `100.x.y.z` — acesse `http://100.x.y.z:8080` no app,
   no modo **Remoto**, com o token

Por que tende a funcionar melhor:

- O Tailscale no Android é um **app nativo** (VPN service), não um binário
  dentro do Termux — sem depender de `/etc/resolv.conf`
- Não usa quick tunnel: a URL/IP é estável
- Criptografia de ponta a ponta, sem expor nada à internet pública

Limitação: os dois aparelhos precisam ter o Tailscale instalado e a mesma conta.

---

## Como está o aparelho agora

- Gateway rodando em `http://192.168.0.6:8080` (token `j4teste2026`)
- Arquivos em `~/gateway/` (server.js, relay.js, cameras.json, index.html)
- Scripts: `~/gateway/start.sh` (sobe o gateway), `~/tunel.sh` (tentativa de túnel)
- `cloudflared` em `~/cloudflared` (arm 32 bits, já existia)
- Nada foi apagado do Termux que já existia antes (lubribot etc. intactos)

### Para reiniciar o gateway depois de desligar o celular

```bash
# abra o Termux e rode:
~/gateway/start.sh j4teste2026
termux-wake-lock
```

---

## Comandos úteis (via USB)

```powershell
# subir o gateway
adb shell "run-as com.termux /data/data/com.termux/files/usr/bin/bash /data/data/com.termux/files/home/gateway/start.sh SEU_TOKEN"

# ver o log
adb shell "run-as com.termux cat /data/data/com.termux/files/home/gateway/gw.log"

# testar do PC
curl http://192.168.0.6:8080/api/ping
```
