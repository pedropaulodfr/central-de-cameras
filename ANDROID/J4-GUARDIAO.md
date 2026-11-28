# Galaxy J4 Core como guardião — funcionando

> Testado e validado em 27/11/2026 no `SM-J410G` (Galaxy J4 Core).
> **Resultado: as câmeras são acessíveis de fora da rede, sem PC.**

---

## ATENCAO: a porta 8080 pertence ao Space Apps

O **J4 Core tambem e o servidor do projeto Space Apps**
(`D:\Documentos\projects\SpaceAppsPage`). La, a porta **8080** e do
`~/site/server.py`, publicado pelo Cloudflare Tunnel `j4core` em:

| Dominio | O que serve |
|---|---|
| `spaceapps.online` e `www.spaceapps.online` | Loja Space Apps |
| `dash.spaceapps.online` | Painel de monitoramento do aparelho |
| `spaceapps.online/casa-3d/` | Pagina da Casa 3D |

**A Central de Cameras usa a porta 8090** e o tunel SSH do serveo
(`cameraspedro.serveousercontent.com`). Ela **nao encosta** na 8080 nem no
Cloudflare do Space Apps.

> Historico: em 27/11/2026 a central subiu na 8080 e o tunel do Space Apps
> passou a servir a pagina das cameras nos tres dominios. Corrigido movendo a
> central para a 8090.

### Regras para nao repetir o erro

1. **Nunca** usar `--port 8080` no `server.js` desta central
2. **Nunca** rodar `pkill cloudflared` no J4: isso derruba o tunel do Space Apps
3. Para reiniciar o Space Apps: `~/watchdog.sh` (ele ja cuida) ou `~/start-tunnel.sh`
4. Antes de subir servico novo no J4, conferir a porta:
   `curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8080/api/stats`
## Resumo

| Peça | Situação |
|---|---|
| Gateway rodando no J4 (Termux) | ✅ |
| As 3 câmeras ao vivo | ✅ |
| Acesso pela rede local | ✅ |
| **Acesso de fora da rede** | ✅ via túnel SSH (serveo.net) |
| Consumo de RAM | ~75 MB |

---

## Como funciona

```
Celular (fora de casa)
      │  HTTPS
      ▼
serveo.net  ◀── SSH reverso ──  J4 Core (Termux)
                                    │  gateway :8090
                                    │  relay.js
                                    ▼
                               Câmeras (rede local)
```

O J4 mantém uma conexão SSH de saída para o `serveo.net`. O serveo publica uma
URL HTTPS pública que entra por esse túnel até o gateway rodando no próprio J4.

Nada é aberto no roteador e não depende do PC.

---

## Por que serveo e não Cloudflare

O `cloudflared` **não funciona** no Termux deste aparelho: conecta ao Cloudflare
mas toda URL pública responde 404/530. Testado com `proot` (quebrou), com
`PROOT_NO_SECCOMP`, com `SSL_CERT_FILE`, com origem por loopback e por IP, com
`--protocol http2` e `--edge-ip-version 4`. Nenhum funcionou, inclusive com um
servidor HTTP mínimo de teste — o problema é o binário Go no Android.

O **SSH usa o resolvedor do Android** (o mesmo do `curl`, que funciona), então
o túnel reverso passa sem gambiarra.

O `localhost.run` também funciona, mas **rotaciona o domínio a cada poucos
minutos** — inviável para uso real.

---

## O que está rodando no aparelho

| Item | Onde |
|---|---|
| Gateway | `~/gateway/` — `server.js`, `relay.js`, `cameras.json` |
| Log do gateway | `~/gateway/gw.log` |
| Túnel SSH | `~/tunel-auto.sh` (loop com reconexão automática) |
| URL pública atual | `~/url-atual.txt` |
| Log do túnel | `~/tunel-auto.log` e `~/ssh.log` |

Token do gateway: **`j4teste2026`**

**URL publica (fixa): `https://cameras.spaceapps.online`

---

## Como usar no dia a dia

### No celular que vai assistir

1. Abra o app **Central de Câmeras**
2. Engrenagem → modo **Remoto**
3. Endereço: a URL que estiver em `~/url-atual.txt` no J4
4. Token: `j4teste2026`

### URL fixa (ja configurada)

A chave SSH do aparelho foi registrada no serveo, entao o subdominio e
**sempre o mesmo**:

```
https://cameras.spaceapps.online
```

O `cameraspedro.serveo.net` tambem responde, mas redireciona (302) para o
endereco acima. Use o `.serveousercontent.com` direto no app.

Se ainda quiser conferir o que o aparelho registrou:

```bash
# no Termux do J4
cat ~/url-atual.txt
```

Ou pelo USB:

```powershell
adb shell "run-as com.termux cat /data/data/com.termux/files/home/url-atual.txt"
```

### Se o celular reiniciar

Abra o Termux e rode:

```bash
termux-wake-lock
~/gateway/start.sh j4teste2026 &
~/tunel-auto.sh &
```

---

## Limitações honestas

| Limitação | Impacto | Como resolver de vez |
|---|---|---|
| URL muda ao reconectar | Precisa atualizar no app | Registrar a chave no serveo (1 login Google/GitHub) para subdomínio fixo |
| Android pode matar o Termux | Túnel para | `termux-wake-lock` + desativar otimização de bateria |
| Reinício do celular | Nada sobe sozinho | Abrir o Termux e rodar os 2 comandos |
| Bateria carregando 24h | Desgasta a bateria | TV Box (sem bateria) é melhor a longo prazo |
| `modo: copy` | ~2-4 Mbps por câmera | Sem GPU no celular não dá para transcodificar |

### URL fixa — já configurada

A chave SSH do aparelho foi registrada no serveo, então o subdomínio é sempre
o mesmo. O `tunel-auto.sh` já usa essa configuração:

```bash
~/tunel-auto.sh              # usa cameraspedro por padrão
~/tunel-auto.sh outrosub     # se quiser outro subdomínio
```

Resultado: `https://cameras.spaceapps.online`, sempre igual.

> O serveo responde também em `cameraspedro.serveo.net`, mas com redirecionamento
> (302). Use o endereço `.serveousercontent.com` no app para evitar idas e voltas.

---

## Comandos úteis (via USB)

```powershell
# reiniciar o gateway
adb shell "run-as com.termux /data/data/com.termux/files/usr/bin/bash /data/data/com.termux/files/home/gateway/start.sh j4teste2026"

# ver a URL pública atual
adb shell "run-as com.termux cat /data/data/com.termux/files/home/url-atual.txt"

# ver o log do túnel
adb shell "run-as com.termux tail -5 /data/data/com.termux/files/home/tunel-auto.log"

# testar do PC
curl https://SUA-URL-AQUI/api/ping
```

---

## Verificação feita

```
GET /api/ping      -> {"ok":true,"versao":"1.0","Cameras":3}
GET /api/cameras   -> icsee ao vivo | yoosee-cozinha ao vivo | yoosee-sala ao vivo
GET /hls/*         -> segmentos de 40-143 KB em ~1,5 s
App no aparelho    -> modo "remoto", 3 câmeras "ao vivo", vídeo em tempo real
```

---

## Migracao para o Cloudflare (28/11/2026)

O tunel SSH do serveo **nao funciona no Android 16**. O Chrome e o app do Redmi
falham com `ERR_SSL_PROTOCOL_ERROR` / "Problema no certificado HTTPS", embora a
mesma URL abra normalmente no PC.

Solucao adotada: publicar a central no **mesmo Cloudflare Tunnel do Space Apps**
(`j4core`), que usa o TLS do Cloudflare e funciona em qualquer Android.

| Dominio | Porta | O que serve |
|---|---|---|
| `spaceapps.online` / `www` | 8080 | Loja Space Apps |
| `dash.spaceapps.online` | 8080 | Monitor do aparelho |
| `spaceapps.online/casa-3d/` | 8080 | Casa 3D |
| **`cameras.spaceapps.online`** | **8090** | **Central de Cameras** |

Como foi feito (sem precisar de token da API):

```bash
# cria o CNAME usando o cert.pem do proprio tunel
proot -b "$PREFIX/etc/resolv.conf:/etc/resolv.conf" -b /dev -b /proc -b /sys \
  ~/cloudflared tunnel route dns j4core cameras.spaceapps.online

# adiciona o ingress no ~/.cloudflared/config.yml
#   - hostname: cameras.spaceapps.online
#     service: http://127.0.0.1:8090

# reinicia o tunel (sempre via proot, nunca solto)
~/start-tunnel.sh
```

O serveo foi desativado. O script `~/tunel-auto.sh` continua no aparelho como
alternativa, mas nao e mais iniciado.

### App v2.1

O app ganhou reconexao automatica: quando o stream falha por instabilidade, ele
tenta de novo ate 6 vezes, com 3 s de intervalo. O timeout de leitura subiu de
18 s para 35 s (o tunel pode demorar). Sem isso, o tile ficava travado em
"sem sinal" mesmo com o gateway saudavel.