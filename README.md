# Projeto: Ferramenta de Criptografia Educacional (Backup seguro)

> **Aviso importante — Leia antes de usar**
>
> Este repositório foi criado com propósito **EXCLUSIVAMENTE EDUCACIONAL** e para oferecer uma alternativa segura ao conteúdo do curso que demonstrava ransomware. **Não ajudarei a criar software para fins maliciosos, extorsão, propagação ou dano.**
>
> O objetivo deste projeto é: mostrar como funciona a criptografia de arquivos de forma segura, criar ferramentas para **backup criptografado** e ensinar boas práticas de segurança. Use sempre em ambientes controlados (máquina virtual ou pasta sandbox) e **nunca** em sistemas/arquivos de terceiros sem autorização.

---

## Estrutura sugerida do repositório

```
ransomware-educacional-safe/
├── README.md
├── encrypter.py
├── decrypter.py
├── requirements.txt
├── sandbox/
└── LICENSE
```

---

## README.md

### Ransomware

**Ferramenta de Criptografia Educacional (Backup Seguro)**

### Descrição curta

Este projeto mostra, de forma ética e segura, como criptografar e descriptografar arquivos usando Python para fins de **backup seguro** e estudo. **Não é uma ferramenta de ransomware** e não deve ser usada para atividades maliciosas.

### Aviso legal e ético

* Realize todos os testes somente em **ambientes controlados** (VMs, pastas sandbox) e com arquivos que você possua.
* Não use este código contra qualquer sistema sem permissão explicita.
* O autor não se responsabiliza por uso indevido.

### Objetivo do projeto

* Aprender conceitos básicos de criptografia simétrica com Fernet (biblioteca `cryptography`).
* Implementar scripts de encriptação e decriptação de arquivos para backup.
* Documentar procedimentos e boas práticas.

### Requisitos

* Python 3.8+
* Biblioteca `cryptography`

Instalar dependências:

```bash
pip install -r requirements.txt
```

`requirements.txt`:

```
cryptography>=3.4.7
```

### Como usar (exemplo seguro)

1. Coloque alguns arquivos de teste dentro da pasta `/sandbox`.
2. Gere uma chave e salve em `key.key` (o script `encrypter.py` oferece opção para gerar):

```bash
python encrypter.py --generate-key key.key
```

3. Criptografe todos os arquivos na pasta `sandbox` (os originais são substituídos por versões criptografadas com sufixo `.encrypted` por padrão):

```bash
python encrypter.py --dir sandbox --key key.key
```

4. Para descriptografar:

```bash
python decrypter.py --dir sandbox --key key.key
```

### Boas práticas

* Armazene a chave (`key.key`) em local seguro e faça backup offline.
* Teste em arquivos de amostra antes de usar em qualquer dado real.
* Não compartilhe a chave com pessoas não autorizadas.

---

## `encrypter.py` — versão educativa e segura

```python
#!/usr/bin/env python3
"""
encrypter.py
Ferramenta educacional para criptografar arquivos em uma pasta "sandbox".
Uso seguro: sempre em ambiente controlado.
"""

import argparse
import os
from cryptography.fernet import Fernet


def gerar_chave(path):
    key = Fernet.generate_key()
    with open(path, "wb") as f:
        f.write(key)
    print(f"Chave gerada e salva em: {path}")


def carregar_chave(path):
    with open(path, "rb") as f:
        return f.read()


def criptografar_arquivo(path_file, fernet):
    with open(path_file, "rb") as f:
        data = f.read()
    token = fernet.encrypt(data)
    out_path = path_file + ".encrypted"
    with open(out_path, "wb") as f:
        f.write(token)
    # opcional: remover arquivo original com confirmação manual
    os.remove(path_file)
    print(f"Criptografado: {path_file} -> {out_path}")


def criptografar_diretorio(dir_path, key_path):
    key = carregar_chave(key_path)
    fernet = Fernet(key)

    for root, dirs, files in os.walk(dir_path):
        for filename in files:
            # Proteção: não processa arquivos de chave nem arquivos já criptografados
            if filename == os.path.basename(key_path):
                continue
            if filename.endswith(".encrypted"):
                continue
            full = os.path.join(root, filename)
            criptografar_arquivo(full, fernet)


def main():
    parser = argparse.ArgumentParser(description="Criptografa arquivos em um diretório (educacional)")
    parser.add_argument("--dir", help="Diretório para criptografar", default="sandbox")
    parser.add_argument("--key", help="Caminho para chave (arquivo)", default="key.key")
    parser.add_argument("--generate-key", help="Gera uma chave e salva no caminho informado", nargs="?", const="key.key")

    args = parser.parse_args()

    if args.generate_key is not None:
        gerar_chave(args.generate_key)
        return

    if not os.path.isdir(args.dir):
        print(f"Diretório não encontrado: {args.dir}")
        return

    if not os.path.isfile(args.key):
        print(f"Chave não encontrada: {args.key}. Gere com --generate-key")
        return

    # Confirmação do usuário para evitar uso acidental
    confirm = input(f"Tem certeza que quer criptografar todos os arquivos em '{args.dir}'? [sim/no]: ")
    if confirm.strip().lower() != "sim":
        print("Operação cancelada.")
        return

    criptografar_diretorio(args.dir, args.key)


if __name__ == "__main__":
    main()
```

## `decrypter.py` — versão educativa e segura

```python
#!/usr/bin/env python3
"""
decrypter.py
Descriptografa arquivos com sufixo .encrypted usando a chave correta.
"""

import argparse
import os
from cryptography.fernet import Fernet


def carregar_chave(path):
    with open(path, "rb") as f:
        return f.read()


def descriptografar_arquivo(path_file, fernet):
    with open(path_file, "rb") as f:
        token = f.read()
    data = fernet.decrypt(token)
    # Remove sufixo ".encrypted"
    if path_file.endswith(".encrypted"):
        out_path = path_file[:-10]
    else:
        out_path = path_file + ".decrypted"
    with open(out_path, "wb") as f:
        f.write(data)
    os.remove(path_file)
    print(f"Descriptografado: {path_file} -> {out_path}")


def descriptografar_diretorio(dir_path, key_path):
    key = carregar_chave(key_path)
    fernet = Fernet(key)

    for root, dirs, files in os.walk(dir_path):
        for filename in files:
            if filename == os.path.basename(key_path):
                continue
            if not filename.endswith(".encrypted"):
                continue
            full = os.path.join(root, filename)
            try:
                descriptografar_arquivo(full, fernet)
            except Exception as e:
                print(f"Falha ao descriptografar {full}: {e}")


def main():
    parser = argparse.ArgumentParser(description="Descriptografa arquivos em um diretório (educacional)")
    parser.add_argument("--dir", help="Diretório para descriptografar", default="sandbox")
    parser.add_argument("--key", help="Caminho para chave (arquivo)", default="key.key")

    args = parser.parse_args()

    if not os.path.isdir(args.dir):
        print(f"Diretório não encontrado: {args.dir}")
        return

    if not os.path.isfile(args.key):
        print(f"Chave não encontrada: {args.key}")
        return

    confirm = input(f"Tem certeza que quer descriptografar todos os arquivos em '{args.dir}'? [sim/no]: ")
    if confirm.strip().lower() != "sim":
        print("Operação cancelada.")
        return

    descriptografar_diretorio(args.dir, args.key)


if __name__ == "__main__":
    main()
```

---

## Testes recomendados (em VM / pasta sandbox)

1. Criar VM Kali ou usar seu ambiente local isolado.
2. Criar pasta `sandbox/` e adicionar arquivos de exemplo (textos, imagens pequenas).
3. Gerar chave: `python encrypter.py --generate-key key.key`.
4. Criptografar: `python encrypter.py --dir sandbox --key key.key` (confirme com `sim`).
5. Verificar que arquivos terminam com `.encrypted` e que os originais foram removidos (comportamento intencional).
6. Descriptografar: `python decrypter.py --dir sandbox --key key.key` (confirme com `sim`).

---
