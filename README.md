# zh-compress

Skill do Claude Code que ativa uma persona de resposta em chinês simplificado (zh-CN) técnico e denso, para reduzir o consumo de tokens de saída mantendo precisão.

## O que faz

Quando ativada, a skill instrui o Claude a:
- Responder em zh-CN, sem saudações ou frases de cortesia.
- Manter termos técnicos (linguagens, APIs, comandos) em inglês.
- Usar sintaxe compacta e vocabulário técnico denso, sem sacrificar correção gramatical.

Ver [`SKILL.md`](./SKILL.md) para as regras completas e exemplos.

## Instalação (uso nativo no Claude Code)

Copie ou linke a pasta da skill para o diretório de skills pessoais do Claude Code:

```bash
ln -s "$(pwd)/zh-compress" ~/.claude/skills/zh-compress
```

Isso deixa o repositório como fonte da verdade: qualquer alteração no `SKILL.md` aqui reflete automaticamente na skill instalada. Após linkar, a skill fica disponível em qualquer sessão do Claude Code na máquina, invocável via `/zh-compress` ou automaticamente quando o contexto da conversa casar com a descrição.

Alternativa sem symlink (cópia estática, precisa repetir a cada atualização):

```bash
cp -r zh-compress ~/.claude/skills/zh-compress
```

## Desenvolvimento

Edite `SKILL.md` diretamente. Mudanças no frontmatter `description` afetam quando a skill é automaticamente ativada — mantenha a descrição específica e com gatilhos claros para evitar falso positivo/negativo de trigger.
