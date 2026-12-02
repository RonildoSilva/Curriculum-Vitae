# Onde cada fato mora

| Fato | Fonte primária | Como extrair | Observações |
|---|---|---|---|
| Cargos, datas, empresas | `_raw/linkedin-perfil-atual.md` seção Experiência | leitura direta | Export do LinkedIn. Datas oficiais. Regenerar com `scripts/linkedin-scrape-console.js` se estiver velho (data no cabeçalho). |
| Bullets redigidos por cargo | `LINKEDIN.md` seção 6 | leitura direta | Bullets prontos, mas os da WeCogno contam commits, PRs e testes: use como fonte do que foi feito e reescreva por entrega, sem contagens de atividade. Marcadores `[ ]` indicam número desconhecido: não invente. |
| Contatos, URL, localização | `LINKEDIN.md` seção 2; `../documentos-publicos/09-curriculo/curriculo-ronildo-silva-msc-de-en.pdf` | `pdftotext -layout` | Telefone está no PDF (já público). Localização diverge entre fontes: perguntar ou usar "remoto". |
| Formação, diplomas | `CLAUDE.md` seção Formação; `../documentos-publicos/01-formacao-academica/` | leitura direta | Mestrado 2020–2023 (diploma jan 2024). Bacharelado 2014–2019 (diploma 2020). Técnico IFCE 2009–2013. Aprovado em seleção de doutorado UFC. |
| Publicações e método | `../documentos-publicos/04-producao-cientifica/*.pdf` | `pdftotext -layout ... \| grep -i -E "abstract\|dataset\|MAE\|teste"` | O artigo SBBD 2023 traz datasets (BPI 12, Helpdesk 17), partição 60/20/20 temporal e MAE. Use quando a vaga valoriza perfil analítico. |
| Certificações | `CLAUDE.md` seção Certificações; `LINKEDIN.md` seção 12 | leitura direta | HCIA-AI vale 3 anos (emitido fev 2024). |
| Docência e pesquisa | `CLAUDE.md`; `../documentos-publicos/05-docencia/`, `../documentos-publicos/06-projetos-pesquisa/` | leitura direta | Instrutor Huawei, monitorias, 4 projetos financiados. |
| Cursos | `data/catalogo.json`; `LINKEDIN.md` seção 18 | `python3 -c` ou `jq` | 148 cursos; cite só os 3 a 5 relevantes à vaga. |
| Idiomas | `CLAUDE.md`; `../documentos-publicos/02-idiomas/` | leitura direta | Inglês C2 (EF Level 16). |
| Skills declaradas no LinkedIn | `_raw/linkedin-perfil-atual.md` linha "Competências (100)" | `grep -i <tecnologia>` | Se a tecnologia não está nem aí, tratar como inexistente até prova em git. |
| Entregas na WeCogno | `~/GithubProjects/datarisk.io/{churn-ai,datarisk-churnai-platform,app-score-bet}` | `scripts/evidencias-git.sh`; `git log --author=ronildo -i --format='%s'` para ler o que foi entregue | Autor: `ronildo.silva@datarisk.io`. Canvases em `docs/spdd/canvases/`. Os assuntos dos commits dizem o que foi construído; as contagens só verificam. |
| Uso de ferramentas de IA | `~/.claude/projects/` (um diretório por projeto), `CLAUDE.md` e `.claude/` nos repos, `~/.gemini`, `~/.cursor` | `ls`, `find -maxdepth 3 -name CLAUDE.md` | Em set 2026: Claude Code em 22 projetos, Gemini CLI presente, Cursor ausente. |
| Casos reais para entrevista | `cvs/perguntas-entrevista.md` | leitura direta | Respostas já validadas pelo usuário. Big Data Ceará: cruzamento do CadÚnico (Proteção Social) com o Ceará Digital (SEPLAG) para o Criança Feliz; bases anonimizadas sem relação 1:1, hash do CPF como chave comum, particionamento, data drift por timestamp; 60% menos armazenamento e consultas 3x mais rápidas. Pode virar bullet do CV. |
| Vagas e CVs gerados | `cvs/_raw/` e `cvs/<vaga>/` | leitura direta | Ignorados pelo git (`cvs/*`). A única exceção é `cvs/perguntas-entrevista.md`, que não tem empresa nem salário. O repo é público. |
| PDF do currículo | `dist/build.sh`, `dist/cv.css` | `dist/build.sh <arquivo>.md` | Versionados. Os `.md`/`.pdf` gerados em `dist/` são ignorados (têm telefone). |

## Currículos anteriores para comparar tom

- `../documentos-publicos/09-curriculo/curriculo-ronildo-silva-msc-de-en.pdf`: mais recente antes desta skill, foco em dados e backend. Tem "apaixonado" no resumo, evitar.
- `_raw/lattes/*.pdf` (local, fora do git): Lattes completo exportado, útil para datas de bolsa e projetos. Versão pública: http://lattes.cnpq.br/1445392245409691
- `cvs/*/cv.md`: currículos gerados por esta skill, um por vaga.

## Fatos conhecidos sem documento oficial (confirmar com o usuário antes de usar)

- Docência atual: professor de ensino superior na UniCatólica de Quixadá desde fev 2026 (CLT, 12 h/semana). Disciplinas de web, redes, arquitetura de computadores e IA; orienta 8 TCCs e estágio supervisionado em web; coordenou o projeto de pesquisa GPISE sobre evasão em SI (Radar Acadêmico). Artigo apresentado no 21º CBS (Uni-FACEF, nov 2026) e publicado como resumo expandido nos anais (p. 127–144, ISBN 978-65-84409-27-9, DOI do volume 10.29327/5988556; o artigo não tem DOI próprio), com os orientandos Francisca Bianca da Silva e Isaac da Silva Viana; código e dados no Zenodo, DOI 10.5281/zenodo.23516272 (v1.0.0, out 2026, MIT + CC-BY-4.0). ORCID: 0009-0008-4629-117X. Informado pelo usuário em set/out 2026. Desde set/2026 consta no Lattes (Professor Assistente, celetista, 12 h) e tem entrada pronta no LINKEDIN.md (6.2); não citar salário.
- WeCogno, contexto da empresa: `_raw/WeCogno_Apresentacao_IA.pptx` (local, fora do git; tem casos de clientes e fontes internas). Use só os números públicos da empresa (fundada em 2017 como Datarisk, Machine Learning as a Service, +1 bilhão de scores, +600 soluções de IA, 10 verticais) como contexto, nunca como entrega do usuário. Os resultados de clientes do slide 6 não são dele.
- WeCogno: contrato PJ (prestação de serviços), não CLT. Informado pelo usuário em 11/11/2026. Em formulários (Lattes, cadastros) o vínculo é "Outro: prestador de serviços (PJ)" ou "Colaborador", nunca "Celetista".
- Detalhes técnicos de FCPC, New Rizon e ExACTa: só o texto curto do LinkedIn.
