# Execution Environment — UBI 10 + Python 3.14 + ansible-core 2.22.1

Este é um Execution Environment (EE) do Ansible criado com o `ansible-navigator builder`
(que usa o `ansible-builder` por baixo, com o schema **versão 3**).

| Componente        | Versão / Origem                                             |
|-------------------|-------------------------------------------------------------|
| Imagem base       | `registry.access.redhat.com/ubi10/ubi:latest` (RHEL 10 UBI) |
| Python            | 3.14 — RPM `python3.14` do AppStream do UBI 10 (`/usr/bin/python3.14`) |
| ansible-core      | 2.22.1                                                      |
| ansible-runner    | última versão disponível no PyPI                            |
| git               | RPM `git` do UBI 10                                         |
| sshpass           | 1.09, compilado do código-fonte oficial (SSH com senha)     |
| Tag da imagem     | `localhost/ee-ubi10-py314:2.22.1`                           |

> **Sobre as versões do Python:** o UBI 10 traz o Python **3.12** como `python3` do
> sistema, e o **3.14** como pacote adicional (`python3.14`). O ansible-core 2.22 exige
> Python **>= 3.13** no controller, então o EE usa o `python3.14`. O `python3` (3.12)
> continua na imagem porque o próprio sistema depende dele, mas o Ansible não o usa.

## Estrutura

```
.
├── execution-environment.yml   # Definição do EE (ansible-builder v3)
├── requirements.yml            # Collections Ansible (ansible-galaxy)
├── requirements.txt            # Dependências Python (pip)
├── bindep.txt                  # Dependências de sistema (dnf)
├── ansible-navigator.yml       # Configuração do navigator para usar o EE
└── README.md
```

## Pré-requisitos

- Podman (ou Docker)
- `ansible-navigator` e `ansible-builder` >= 3.0:

  ```bash
  pip install --user ansible-navigator ansible-builder
  ```

- Acesso a `registry.access.redhat.com`, `pypi.org` e `downloads.sourceforge.net`
  (código-fonte do sshpass) durante o build.

## Como funciona o build

O `execution-environment.yml` define:

1. **`images.base_image`** — UBI 10 como imagem base.
2. **`dependencies.python_interpreter`**:
   - `package_system: python3.14` — o ansible-builder instala o RPM via `dnf` na etapa base;
   - `python_path: /usr/bin/python3.14` — esse é o interpretador usado em todas as etapas
     do build e pelo Ansible na imagem final. O pip é criado pelo `ensurepip` a partir do
     pacote `python3.14-pip-wheel`, que é instalado como dependência do RPM.
3. **`dependencies.ansible_core`** — instala `ansible-core==2.22.1` via pip.
4. **`dependencies.ansible_runner`** — instala o `ansible-runner` (necessário para o navigator/AAP).
5. **`dependencies.galaxy|python|system`** — instala collections, libs Python e pacotes RPM
   listados nos arquivos de requisitos.
6. **`additional_build_steps.prepend_builder`** — compila o **sshpass** na etapa `builder`:
   instala gcc/make, baixa `sshpass-1.09.tar.gz`, confere o **SHA512** (o mesmo usado pelo
   pacote do Fedora) e instala o binário em `/usr/local/bin/sshpass`.
7. **`additional_build_steps.append_final`** — copia apenas o binário do sshpass da
   etapa `builder` para a imagem final (sem gcc/make) e valida a imagem com
   `python3.14 --version`, `ansible --version`, `git --version` e `sshpass -V`.

### Por que o sshpass é compilado?

O Ansible precisa do `sshpass` para conexões SSH com **senha** (`ansible_password`,
`--ask-pass`). No UBI 10 ele não está disponível por pacote:

- não faz parte dos repositórios UBI (BaseOS/AppStream/CRB);
- foi **retirado do EPEL 10** porque passou a fazer parte do RHEL 10.0 (rhbz#2350078). Só que ele
  fica no AppStream completo do RHEL, que exige assinatura;
- o plugin `paramiko_ssh`, que dispensava o sshpass, não existe mais no ansible-core 2.22.

Por isso ele é compilado a partir do tarball oficial, com o checksum conferido.
A versão e o checksum podem ser alterados pelos build-args `SSHPASS_VERSION` e `SSHPASS_SHA512`.

> Se o build for feito em um host RHEL 10 registrado (com as assinaturas montadas no
> container), dá para trocar a compilação por `sshpass [platform:rpm]` no `bindep.txt`.

## Build

No diretório do projeto:

```bash
ansible-navigator builder build \
  --ee false \
  --tag ee-ubi10-py314:2.22.1 \
  -v 3
```

- `--ee false` faz o `ansible-builder` rodar no host (evita usar o próprio EE, que ainda não existe).
- `-v 3` mostra a saída detalhada do build.
- O contexto gerado (Containerfile + arquivos) fica em `./context/`.

Para gerar apenas o Containerfile, sem construir a imagem:

```bash
ansible-builder create -v 3
```

> A imagem final tem cerca de 450 MB.

## Validação

```bash
# Imagem criada
podman images localhost/ee-ubi10-py314

# Versões dentro do EE
podman run --rm localhost/ee-ubi10-py314:2.22.1 python3.14 --version
podman run --rm localhost/ee-ubi10-py314:2.22.1 ansible --version
podman run --rm localhost/ee-ubi10-py314:2.22.1 git --version
podman run --rm localhost/ee-ubi10-py314:2.22.1 sshpass -V

# Pelo navigator (usa o ansible-navigator.yml deste diretório)
ansible-navigator exec -- ansible localhost -m ping

# Inspecionar o EE (collections, pacotes Python, SO)
ansible-navigator images --mode interactive
```

Saída esperada:

```
Python 3.14.10
ansible [core 2.22.1]
  python version = 3.14.10 ... (/usr/bin/python3.14)
git version 2.52.1
sshpass 1.09
```

> Dentro do EE, `python3 --version` retorna **3.12** (Python do sistema). Isso é normal:
> o Ansible usa o `/usr/bin/python3.14`. A descoberta de interpretador também escolhe o
> 3.14 para os módulos executados em `localhost`.

## Uso

Com o `ansible-navigator.yml` deste diretório, o navigator já usa a imagem local:

```bash
ansible-navigator run playbook.yml -i inventory
```

Ou de qualquer lugar, informando a imagem explicitamente:

```bash
ansible-navigator run playbook.yml -i inventory \
  --eei localhost/ee-ubi10-py314:2.22.1 --pp never -m stdout
```

### SSH com senha

Inventário de exemplo:

```ini
[servidores]
srv01 ansible_host=10.0.0.10

[servidores:vars]
ansible_user=automacao
```

Execução pedindo a senha interativamente:

```bash
ansible-navigator run playbook.yml -i inventory -m stdout --ask-pass
```

Também dá para usar `ansible_password` no inventário, mas **guarde a senha com
ansible-vault** e nunca em texto puro.

> Na primeira conexão, o `sshpass` não consegue responder à confirmação da chave do host.
> Inclua os hosts no `known_hosts` montado no EE ou, só em laboratório, use
> `ansible_ssh_common_args='-o StrictHostKeyChecking=accept-new'`.

## Customização

- **Collections:** adicione em `requirements.yml`:

  ```yaml
  collections:
    - name: ansible.posix
    - name: community.general
  ```

- **Bibliotecas Python:** adicione em `requirements.txt` (ex.: `jmespath`, `netaddr`).
  Bibliotecas que precisem ser compiladas (sem wheel pronta) exigem `gcc` e
  `python3.14-devel`: adicione-os no `bindep.txt` com o perfil `[compile]`, por exemplo
  `gcc [compile platform:rpm]` e `python3.14-devel [compile platform:rpm]`. Assim eles
  são usados apenas na etapa de build e não ficam na imagem final.
- **Pacotes do sistema:** adicione em `bindep.txt` com o perfil `[platform:rpm]`.

Depois de alterar qualquer arquivo, rode o build novamente.

## Publicação em um registry

```bash
podman tag localhost/ee-ubi10-py314:2.22.1 quay.io/<org>/ee-ubi10-py314:2.22.1
podman login quay.io
podman push quay.io/<org>/ee-ubi10-py314:2.22.1
```

## Observações

- A imagem UBI 10 pode ser usada e redistribuída livremente, mas fica limitada aos
  repositórios UBI. Pacotes fora deles exigem uma assinatura do RHEL no host de build.
- O cryptography pode exibir um `CryptographyDeprecationWarning` sobre DSA ao rodar o
  `ansible`. Isso é só um aviso e não afeta o funcionamento.
- Durante o build, o pip avisa `Running pip as the 'root' user`. Isso é esperado em
  builds de container e pode ser ignorado.
