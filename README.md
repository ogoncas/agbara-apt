# Agbara Linux — Repositório APT

Repositório oficial de pacotes `.deb` próprios do **Agbara Linux**.

### Projetos Empacotados
* `xfce-store` — https://github.com/ogoncas/xfce-store
* `gerenciador-usuario` — https://github.com/ogoncas/gerenciador-usuario
* `xfce4-modern-menu` — https://github.com/ogoncas/xfce4-modern-menu
* `agbara-snapshots` — https://github.com/ogoncas/agbara-snapshots
* `qogir-cursor-theme` — https://github.com/vinceliuice/Qogir-icon-theme/tree/master/src/cursors

## Como adicionar o repositório

### 1. Importar a chave GPG
```
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://ogoncas.github.io/agbara-apt/public.key | sudo gpg --dearmor --yes -o /etc/apt/keyrings/agbara-apt.gpg
```

### 2. Adicionar a fonte ao APT

```
echo "deb [signed-by=/etc/apt/keyrings/agbara-apt.gpg] https://ogoncas.github.io/agbara-apt/ ./" | sudo tee /etc/apt/sources.list.d/agbara-apt.list
```

### 3. Atualizar e instalar pacotes

```
sudo apt update
sudo apt install <nome-do-pacote>
```

---

## Estrutura

* `pool/main/` — Pacotes `.deb` do Agbara Linux
* `Packages` / `Packages.gz` — Índice de pacotes disponíveis
* `Release` / `InRelease` / `Release.gpg` — Metadados e assinaturas GPG
* `public.key` — Chave pública para verificação dos pacotes
