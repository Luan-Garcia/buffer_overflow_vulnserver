# Exploit de Stack Overflow no Vulnserver (TRUN)

Este repositório contém o *write-up* completo e o script de exploração para a vulnerabilidade de Stack Buffer Overflow no comando `TRUN` do Vulnserver.

O *write-up* detalha a metodologia de 5 passos para um exploit estável, incluindo Fuzzing, controle de EIP, e o *troubleshooting* de *badchars* no prefixo do comando (`/../` vs. `/../`) que foi a chave para a execução bem-sucedida do *shellcode*.

---

## ⚠️ AVISO LEGAL DE USO

**Este projeto é estritamente para fins educacionais e de pesquisa em cibersegurança.**

Não me responsabilizo pelo mau uso de qualquer informação aqui contida. O uso de ferramentas para atacar alvos sem autorização prévia é ilegal. **Use apenas em ambientes de laboratório controlados.**

---

## 🛠️ Setup do Laboratório

* **Vítima:** Windows 7 32-bit
* **Alvo:** `Vulnserver.exe` (com `NXCompat: False`, provando que o DEP estava desativado)
* **Depurador:** `Immunity Debugger` (com Python 2.7 e `mona.py`)
* **Atacante:** Parrot OS

---

## 🔬 Metodologia de Exploração

O processo seguiu 5 etapas:

### Passo 1: Fuzzing

* **Ação:** Usei um *fuzzer* em Python para enviar strings de tamanho crescente ao comando `TRUN /.:/`.
* **Resultado:** O `Vulnserver.exe` travou (crash) de forma consistente com um payload de aproximadamente **2100 bytes**.

### Passo 2: Encontrando o Offset (Controlando o EIP)

* **Ação:** Usei uma string única (Sequência de De Bruijn) de 2100 bytes gerada pelo `msf-pattern_create` e enviei ao programa.
* **Resultado:** O `EIP` foi sobrescrito com um valor único. Usando `msf-pattern_offset`, o *offset* exato foi identificado em **2003 bytes**.

### Passo 3: Identificando Badchars (O "Bug" Oculto)

* **Ação:** Testei o exploit com *payloads* de teste (`calc.exe`, `messagebox`) gerados com `-b "\x00"`, mas eles continuaram travando o `Vulnserver.exe`.
* **Diagnóstico:** Isso provou que o problema não era o `DEP` (que estava desligado), mas sim *badchars* adicionais. A suspeita caiu sobre o próprio prefixo do comando (`/.:/`).
* **Teste:** Enviei todos os bytes (`\x01` a `\xFF`) e, embora a memória parecesse limpa, os *payloads* do `msfvenom` (que são complexos) ainda falhavam.
* **Solução:** Mudei o prefixo do comando para `TRUN /../` (que é "limpo" de caracteres especiais).

### Passo 4: Encontrando o Redirecionamento (JMP ESP)

* **Ação:** Com o `DEP` desligado, a estratégia é pular (`JMP`) de volta para a pilha (`ESP`), onde nosso *shellcode* está.
* **Ferramenta:** Usei o `mona.py` no Immunity para analisar os módulos do `Vulnserver` (`!mona modules`).
* **Resultado:** A `essfunc.dll` não tinha proteções (ASLR, etc.). Encontrei um *gadget* `JMP ESP` estável no endereço **`0x62501203`**.

### Passo 5: O Exploit Final

O *payload* final foi montado usando o prefixo "limpo", o *offset* correto, o `JMP ESP` e o *shellcode* (gerado com `-b "\x00"`).

**`Payload = [PREFIX /../] + [Padding 2003] + [EIP (JMP ESP)] + [NOP Sled] + [Shellcode]`**

* **Resultado:** O exploit é executado. O `EIP` pula para o `JMP ESP`. O `ESP` redireciona para o `NOP Sled`, e o *shellcode* é disparado com sucesso, "pipocando" o *reverse shell*.
