# Autoverificação · 04.05

Este arquivo **não** é parecer nem aceite. É uma lista de checagens objetivas que qualquer pessoa pode repetir num clone do repositório. O script verifica rastreabilidade e estrutura. Ele não avalia se o conteúdo é bom: isso cabe ao avaliador do curso.

## O que é verificado

| # | Checagem | Critério do enunciado |
|---|---|---|
| 1 | Toda localização `[hh:mm] Nome` do tracker existe literalmente na transcrição | Tracker: ≥ 70% com `[hh:mm] Nome` válido |
| 2 | Todo caminho `CODIGO` do tracker existe no repositório; há pelo menos 5 | Tracker: ≥ 5 linhas com caminho real |
| 3 | Toda citação `[hh:mm] Nome` em README e `docs/` existe na transcrição | Consistência: nada inventado |
| 4 | Todo link relativo (e âncora de cabeçalho) em README e `docs/` resolve | Nenhum arquivo citado inexistente |
| 5 | Todo ID definido em tabelas do PRD e do FDD tem linha no tracker | Cobertura ≥ 80% |
| 6 | 5 a 8 ADRs no padrão `ADR-NNN-kebab-case.md`, com as seções MADR | ADRs |
| 7 | PRD, FDD e RFC têm um cabeçalho para cada seção obrigatória | Seções obrigatórias |
| 8 | `src/`, `prisma/`, `tests/`, configs e `TRANSCRICAO.md` sem diferença em relação a `e7f6311`, inclusive no working tree | Não alterar o código |

## Como rodar

Requer Python 3.10+ e Git, sem dependências externas. Na raiz do repositório:

```sh
sed -n '/^```python$/,/^```$/p' docs/VALIDACAO.md | sed '1d;$d' > /tmp/verificar_0405.py
python3 /tmp/verificar_0405.py .
```

No Windows, sem `sed`, copie o bloco abaixo para um arquivo e rode `python verificar_0405.py .`.

```python
"""Autoverificação do pacote 04.05. Uso: python3 verificar.py <raiz-do-repo>"""
import re, subprocess, sys, unicodedata
from pathlib import Path

root = Path(sys.argv[1] if len(sys.argv) > 1 else ".").resolve()
falhas = []
def ok(cond, msg):
    print(("OK   " if cond else "FALHA") + " " + msg)
    if not cond: falhas.append(msg)

transcricao = (root / "TRANSCRICAO.md").read_text("utf8")
falas = set(re.findall(r"^(\[\d\d:\d\d\] [A-Za-zÀ-ú]+):", transcricao, re.M))
docs = sorted((root / "docs").rglob("*.md")) + [root / "README.md"]

# 1. Tracker: formato, fontes, localizações
tracker = (root / "docs/TRACKER.md").read_text("utf8")
linhas = [l for l in tracker.splitlines() if l.startswith("| ") and not l.startswith("| ID ") and not l.startswith("|---")]
rows = [[c.strip() for c in l.strip().strip("|").split("|")] for l in linhas]
ok(all(len(r) == 6 for r in rows), f"tracker: {len(rows)} linhas com 6 colunas")
ids = [r[0] for r in rows]
ok(len(ids) == len(set(ids)), "tracker: IDs únicos")
trans = [r for r in rows if r[4] == "TRANSCRICAO"]
cod = [r for r in rows if r[4] == "CODIGO"]
ok(len(trans) + len(cod) == len(rows), "tracker: fonte é TRANSCRICAO ou CODIGO em todas as linhas")
ruins = [r[5] for r in trans if r[5] not in falas]
ok(not ruins, f"tracker: {len(trans)} localizações [hh:mm] Nome existem na transcrição {ruins[:5]}")
caminhos = [re.sub(r"^\[([^\]]+)\]\(.*\)$", r"\1", r[5]) for r in cod]
faltando = [c for c in caminhos if not (root / c).is_file()]
ok(not faltando, f"tracker: {len(cod)} caminhos de código existem {faltando}")
ok(len(trans) / len(rows) >= 0.7, f"tracker: {len(trans)/len(rows):.0%} das linhas com TRANSCRICAO (mínimo 70%)")
ok(len(cod) >= 5, f"tracker: {len(cod)} linhas CODIGO (mínimo 5)")

# 2. Toda citação [hh:mm] Nome nos documentos existe na transcrição
citadas = set()
for d in docs:
    citadas |= set(re.findall(r"\[\d\d:\d\d\] (?:Larissa|Marcos|Bruno|Diego|Sofia)", d.read_text("utf8")))
ok(citadas <= falas, f"documentos: {len(citadas)} citações distintas [hh:mm] Nome existem na transcrição {sorted(citadas - falas)}")

# 3. Links locais resolvem (arquivo e âncora de cabeçalho)
def slug(t):
    t = t.strip().lower()
    t = re.sub(r"[^\w\s-]", "", t)
    return re.sub(r"\s", "-", t)
n_links, quebrados = 0, []
for d in docs:
    for alvo in re.findall(r"\]\(([^)\s]+)\)", d.read_text("utf8")):
        if "://" in alvo or alvo.startswith("mailto:"): continue
        arq, _, ancora = alvo.partition("#")
        destino = (d.parent / arq).resolve() if arq else d
        n_links += 1
        if not destino.exists():
            quebrados.append(f"{d.relative_to(root)} -> {alvo}"); continue
        if ancora and destino.suffix == ".md":
            heads = {slug(h) for h in re.findall(r"^#+ (.+)$", destino.read_text("utf8"), re.M)}
            if ancora not in heads: quebrados.append(f"{d.relative_to(root)} -> {alvo} (âncora)")
ok(not quebrados, f"links: {n_links} links locais resolvidos {quebrados}")

# 4. Cobertura: IDs definidos nos documentos aparecem no tracker
padrao = re.compile(r"^\| (?:\*\*)?([A-Z]{1,6}(?:\d+|-[A-Z0-9]+)(?:-[A-Z0-9]+)*)(?:\*\*)? \|", re.M)
definidos = set()
for nome in ["docs/PRD.md", "docs/FDD.md"]:
    definidos |= set(padrao.findall((root / nome).read_text("utf8")))
definidos |= set(re.findall(r"^- \*\*([A-Z]+-\d+)\.\*\*", (root / "docs/PRD.md").read_text("utf8"), re.M))
cobertos = {i for i in definidos if i in ids}
ok(len(cobertos) / len(definidos) >= 0.8, f"cobertura: {len(cobertos)}/{len(definidos)} IDs dos documentos no tracker ({len(cobertos)/len(definidos):.0%}); sem linha: {sorted(definidos - cobertos)}")

# 5. ADRs: quantidade, nome e seções
adrs = sorted((root / "docs/adrs").glob("ADR-*.md"))
ok(5 <= len(adrs) <= 8 and all(re.fullmatch(r"ADR-\d{3}-[a-z0-9]+(-[a-z0-9]+)*\.md", a.name) for a in adrs), f"ADRs: {len(adrs)} arquivos no padrão ADR-NNN-kebab")
for a in adrs:
    t = a.read_text("utf8")
    falta = [s for s in ["Status", "Contexto", "Decisão", "Opções consideradas", "Consequências", "Prós e contras", "Decisores", "Data da decisão"] if s not in t]
    ok(not falta and "**Positivas**" in t and "**Negativas" in t, f"{a.name}: seções MADR {falta}")

# 6. Seções obrigatórias (um cabeçalho por seção)
def heads(p): return [h.lower() for h in re.findall(r"^##+ (.+)$", (root / p).read_text("utf8"), re.M)]
exig = {
 "docs/PRD.md": ["resumo e contexto", "problema e motivação", "público-alvo e cenários de uso", "objetivos e métricas de sucesso", "escopo", "fora de escopo", "requisitos funcionais", "requisitos não funcionais", "decisões e trade-offs", "dependências", "riscos e mitigação", "critérios de aceitação", "estratégia de testes e validação"],
 "docs/FDD.md": ["contexto e motivação técnica", "objetivos técnicos", "escopo e exclusões", "integração com o sistema existente", "estrutura de arquivos", "modelo de dados", "fluxos detalhados", "contratos públicos", "matriz de erros", "estratégias de resiliência", "observabilidade", "dependências e compatibilidade", "critérios de aceite técnicos", "riscos e mitigação"],
 "docs/RFC.md": ["tl;dr", "contexto e problema", "proposta técnica", "alternativas consideradas", "questões em aberto para a revisão", "impacto e riscos", "decisões relacionadas"],
}
for p, req in exig.items():
    h = heads(p); falta = [r for r in req if r not in h]
    ok(not falta, f"{p}: cabeçalhos obrigatórios {falta}")

# 7. Código, esquema, testes, configs e transcrição intactos desde a base
base = "e7f6311"
protegidos = ["src", "prisma", "tests", "TRANSCRICAO.md", "package.json", "package-lock.json", "docker-compose.yml", "tsconfig.json", "tsconfig.build.json", "vitest.config.ts", ".eslintrc.json", ".prettierrc", ".env.example"]
r = subprocess.run(["git", "-C", str(root), "diff", "--quiet", base, "--", *protegidos])
u = subprocess.run(["git", "-C", str(root), "ls-files", "--others", "--exclude-standard", "--", "src", "prisma", "tests"], capture_output=True, text=True).stdout.strip()
ok(r.returncode == 0 and not u, f"código intacto: nenhuma diferença em {', '.join(protegidos[:4])} e configs desde {base} (inclui working tree)")

print(f"\n{len(falhas)} falha(s)")
sys.exit(1 if falhas else 0)
```

## Última execução

Saída real em 21/12/2026, no working tree do ciclo 5 (antes do commit), com Python 3.13 no Windows:

```text
OK    tracker: 218 linhas com 6 colunas
OK    tracker: IDs únicos
OK    tracker: fonte é TRANSCRICAO ou CODIGO em todas as linhas
OK    tracker: 191 localizações [hh:mm] Nome existem na transcrição []
OK    tracker: 27 caminhos de código existem []
OK    tracker: 88% das linhas com TRANSCRICAO (mínimo 70%)
OK    tracker: 27 linhas CODIGO (mínimo 5)
OK    documentos: 81 citações distintas [hh:mm] Nome existem na transcrição []
OK    links: 354 links locais resolvidos []
OK    cobertura: 134/134 IDs dos documentos no tracker (100%); sem linha: []
OK    ADRs: 6 arquivos no padrão ADR-NNN-kebab
OK    ADR-001-outbox-no-mysql.md: seções MADR []
OK    ADR-002-retentativas-e-dlq.md: seções MADR []
OK    ADR-003-assinatura-por-endpoint.md: seções MADR []
OK    ADR-004-entrega-e-deduplicacao.md: seções MADR []
OK    ADR-005-worker-separado.md: seções MADR []
OK    ADR-006-padroes-do-oms.md: seções MADR []
OK    docs/PRD.md: cabeçalhos obrigatórios []
OK    docs/FDD.md: cabeçalhos obrigatórios []
OK    docs/RFC.md: cabeçalhos obrigatórios []
OK    código intacto: nenhuma diferença em src, prisma, tests, TRANSCRICAO.md e configs desde e7f6311 (inclui working tree)

0 falha(s)
```

O que o script não cobre: se cada resumo do tracker reflete fielmente a fala citada (conferido por leitura) e se as propostas marcadas no FDD são boas escolhas de desenho (decisão da revisão prevista em [09:50] Larissa).
