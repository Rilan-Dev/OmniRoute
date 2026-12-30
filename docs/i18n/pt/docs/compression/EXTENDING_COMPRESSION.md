# Extending the Compression Pipeline (Português (Portugal))

🌐 **Languages:** 🇺🇸 [English](../../../../compression/EXTENDING_COMPRESSION.md) · 🇪🇹 [am](../../../am/docs/compression/EXTENDING_COMPRESSION.md) · 🇸🇦 [ar](../../../ar/docs/compression/EXTENDING_COMPRESSION.md) · 🇦🇿 [az](../../../az/docs/compression/EXTENDING_COMPRESSION.md) · 🇧🇬 [bg](../../../bg/docs/compression/EXTENDING_COMPRESSION.md) · 🇧🇩 [bn](../../../bn/docs/compression/EXTENDING_COMPRESSION.md) · 🇧🇦 [bs](../../../bs/docs/compression/EXTENDING_COMPRESSION.md) · 🇨🇿 [cs](../../../cs/docs/compression/EXTENDING_COMPRESSION.md) · 🇩🇰 [da](../../../da/docs/compression/EXTENDING_COMPRESSION.md) · 🇩🇪 [de](../../../de/docs/compression/EXTENDING_COMPRESSION.md) · 🇬🇷 [el](../../../el/docs/compression/EXTENDING_COMPRESSION.md) · 🇪🇸 [es](../../../es/docs/compression/EXTENDING_COMPRESSION.md) · 🇪🇪 [et](../../../et/docs/compression/EXTENDING_COMPRESSION.md) · 🇮🇷 [fa](../../../fa/docs/compression/EXTENDING_COMPRESSION.md) · 🇫🇮 [fi](../../../fi/docs/compression/EXTENDING_COMPRESSION.md) · 🇫🇷 [fr](../../../fr/docs/compression/EXTENDING_COMPRESSION.md) · 🇮🇪 [ga](../../../ga/docs/compression/EXTENDING_COMPRESSION.md) · 🇮🇳 [gu](../../../gu/docs/compression/EXTENDING_COMPRESSION.md) · 🇳🇬 [ha](../../../ha/docs/compression/EXTENDING_COMPRESSION.md) · 🇮🇱 [he](../../../he/docs/compression/EXTENDING_COMPRESSION.md) · 🇮🇳 [hi](../../../hi/docs/compression/EXTENDING_COMPRESSION.md) · 🇭🇷 [hr](../../../hr/docs/compression/EXTENDING_COMPRESSION.md) · 🇭🇺 [hu](../../../hu/docs/compression/EXTENDING_COMPRESSION.md) · 🇦🇲 [hy](../../../hy/docs/compression/EXTENDING_COMPRESSION.md) · 🇮🇩 [id](../../../id/docs/compression/EXTENDING_COMPRESSION.md) · 🇳🇬 [ig](../../../ig/docs/compression/EXTENDING_COMPRESSION.md) · 🇮🇹 [it](../../../it/docs/compression/EXTENDING_COMPRESSION.md) · 🇯🇵 [ja](../../../ja/docs/compression/EXTENDING_COMPRESSION.md) · 🇬🇪 [ka](../../../ka/docs/compression/EXTENDING_COMPRESSION.md) · 🇰🇭 [km](../../../km/docs/compression/EXTENDING_COMPRESSION.md) · 🇮🇳 [kn](../../../kn/docs/compression/EXTENDING_COMPRESSION.md) · 🇰🇷 [ko](../../../ko/docs/compression/EXTENDING_COMPRESSION.md) · 🇱🇹 [lt](../../../lt/docs/compression/EXTENDING_COMPRESSION.md) · 🇱🇻 [lv](../../../lv/docs/compression/EXTENDING_COMPRESSION.md) · 🇮🇳 [ml](../../../ml/docs/compression/EXTENDING_COMPRESSION.md) · 🇮🇳 [mr](../../../mr/docs/compression/EXTENDING_COMPRESSION.md) · 🇲🇾 [ms](../../../ms/docs/compression/EXTENDING_COMPRESSION.md) · 🇲🇹 [mt](../../../mt/docs/compression/EXTENDING_COMPRESSION.md) · 🇲🇲 [my](../../../my/docs/compression/EXTENDING_COMPRESSION.md) · 🇳🇵 [ne](../../../ne/docs/compression/EXTENDING_COMPRESSION.md) · 🇳🇱 [nl](../../../nl/docs/compression/EXTENDING_COMPRESSION.md) · 🇳🇴 [no](../../../no/docs/compression/EXTENDING_COMPRESSION.md) · 🇮🇳 [or](../../../or/docs/compression/EXTENDING_COMPRESSION.md) · 🇮🇳 [pa](../../../pa/docs/compression/EXTENDING_COMPRESSION.md) · 🇵🇭 [phi](../../../phi/docs/compression/EXTENDING_COMPRESSION.md) · 🇵🇱 [pl](../../../pl/docs/compression/EXTENDING_COMPRESSION.md) · 🇧🇷 [pt-BR](../../../pt-BR/docs/compression/EXTENDING_COMPRESSION.md) · 🇷🇴 [ro](../../../ro/docs/compression/EXTENDING_COMPRESSION.md) · 🇷🇺 [ru](../../../ru/docs/compression/EXTENDING_COMPRESSION.md) · 🇱🇰 [si](../../../si/docs/compression/EXTENDING_COMPRESSION.md) · 🇸🇰 [sk](../../../sk/docs/compression/EXTENDING_COMPRESSION.md) · 🇸🇮 [sl](../../../sl/docs/compression/EXTENDING_COMPRESSION.md) · 🇷🇸 [sr](../../../sr/docs/compression/EXTENDING_COMPRESSION.md) · 🇸🇪 [sv](../../../sv/docs/compression/EXTENDING_COMPRESSION.md) · 🇰🇪 [sw](../../../sw/docs/compression/EXTENDING_COMPRESSION.md) · 🇮🇳 [ta](../../../ta/docs/compression/EXTENDING_COMPRESSION.md) · 🇮🇳 [te](../../../te/docs/compression/EXTENDING_COMPRESSION.md) · 🇹🇭 [th](../../../th/docs/compression/EXTENDING_COMPRESSION.md) · 🇹🇷 [tr](../../../tr/docs/compression/EXTENDING_COMPRESSION.md) · 🇺🇦 [uk-UA](../../../uk-UA/docs/compression/EXTENDING_COMPRESSION.md) · 🇵🇰 [ur](../../../ur/docs/compression/EXTENDING_COMPRESSION.md) · 🇺🇿 [uz](../../../uz/docs/compression/EXTENDING_COMPRESSION.md) · 🇻🇳 [vi](../../../vi/docs/compression/EXTENDING_COMPRESSION.md) · 🇳🇬 [yo](../../../yo/docs/compression/EXTENDING_COMPRESSION.md) · 🇨🇳 [zh-CN](../../../zh-CN/docs/compression/EXTENDING_COMPRESSION.md) · 🇹🇼 [zh-TW](../../../zh-TW/docs/compression/EXTENDING_COMPRESSION.md)

---

> **RESUMO**: O motor de compressão do OmniRoute é **extensível** — pode registar motores personalizados, distribuir pacotes de idiomas para novos idiomas e compor pipelines encadeados. Este guia mostra como fazê-lo.

**Guias relacionados:**

- [COMPRESSION_GUIDE.md](./COMPRESSION_GUIDE.md) — Visão geral completa do pipeline
- [COMPRESSION_ENGINES.md](./COMPRESSION_ENGINES.md) — Registo de motores e motores incorporados
- [RTK_COMPRESSION.md](./RTK_COMPRESSION.md) — Motor RTK e filtros personalizados
- [COMPRESSION_RULES_FORMAT.md](./COMPRESSION_RULES_FORMAT.md) — Referência do formato dos pacotes de regras

---

## Visão geral

O sistema de compressão tem **3 pontos de extensão**:

| Ponto de extensão       | Caso de utilização                                                                  | Dificuldade |
| ----------------------- | ----------------------------------------------------------------------------------- | ----------- |
| **Motor personalizado** | Adicionar um algoritmo de compressão totalmente novo (p. ex., resumo especializado) | Avançada    |
| **Pacote de idioma**    | Adicionar suporte para um novo idioma natural (p. ex., hindi, árabe)                | Média       |
| **Pipeline encadeado**  | Compor motores existentes numa ordem personalizada                                  | Iniciante   |

```
┌─────────────────────────────────────────────────────────────┐
│                    Estratégia de compressão                  │
│                                                              │
│   Mensagens de entrada ──▶ getEffectiveMode() ──▶ modo       │
│                                              │               │
│                      ┌───────────────────────┼──────────┐    │
│                      │         │         │         │    │    │
│                      ▼         ▼         ▼         ▼    │    │
│                   "rtk"    "lite"   "standard" "stacked"    │
│                      │         │         │         │    │    │
│                      ▼         ▼         ▼         ▼    │    │
│                   Motor     Motor    Motor     engines[]    │
│                   RTK       Lite     Caveman   encadeados   │
│                      │         │         │         │    │    │
│                      └─────────┴─────────┴─────────┘    │    │
│                                      │                    │
│                                      ▼                    │
│                              Saída comprimida              │
└─────────────────────────────────────────────────────────────┘

O seletor de estratégia BASEIA-SE NO MODO: cada pedido seleciona UM modo
(rtk / lite / standard / aggressive / ultra / stacked / off).
Apenas o modo "stacked" encadeia vários motores em sequência.
O modo de ativação automática predefinido é "lite" (não uma cadeia de
prioridade com 3 níveis).
```

---

## Criar um motor de compressão personalizado

A interface do motor (`open-sse/services/compression/engines/types.ts`) é o contrato que todos os motores têm de cumprir. Tem 5 métodos obrigatórios.

### A interface `CompressionEngine`

```ts
interface CompressionEngine {
  id: string; // ID exclusivo do motor
  name: string; // Nome de apresentação
  description: string; // Descrição breve
  icon: string; // Ícone (emoji ou URL)
  targets: CompressionEngineTarget[]; // ["messages", "tool_results", "code_blocks"]
  stackable: boolean; // Pode ser utilizado num pipeline encadeado
  stackPriority: number; // Ordem nos pipelines encadeados (menor = mais cedo)
  metadata: CompressionEngineMetadata;

  apply(body, options?): CompressionResult;
  compress(body, config?): CompressionResult;
  getConfigSchema(): EngineConfigField[];
  validateConfig(config): EngineValidationResult;
}
```

### Exemplo mínimo: motor de espaços em branco

O motor mais simples possível — remove os espaços em branco adicionais das mensagens.

````ts
import type { CompressionEngine } from "omniroute/compression/engines/types";
import { registerCompressionEngine } from "omniroute/compression/engines/registry";

function preserveCodeBlocks(text: string): string {
  // Dividir pelos marcadores de blocos de código e preservar os espaços em branco no interior dos mesmos
  const parts = text.split(/(```[\s\S]*?```)/);
  return parts
    .map((part) => {
      if (part.startsWith("```")) {
        return part; // Não modificar os blocos de código
      }
      return part.replace(/\n{3,}/g, "\n\n"); // Aplicar apenas à prosa
    })
    .join("");
}

const whitespaceEngine: CompressionEngine = {
  id: "whitespace",
  name: "Whitespace Stripper",
  description: "Removes extra whitespace and blank lines",
  icon: "📝",
  targets: ["messages", "tool_results"],
  stackable: true,
  stackPriority: 100, // Executar DEPOIS de caveman/rtk

  metadata: {
    id: "whitespace",
    name: "Whitespace Stripper",
    description: "Removes extra whitespace and blank lines",
    inputScope: "messages",
    targetLatencyMs: 5,
    supportsPreview: true,
    stable: true,
  },

  apply(body, options) {
    return this.compress(body, options?.config);
  },

  compress(body, config = {}) {
    let originalLength = 0;
    let compressedLength = 0;

    // Percorrer o array de mensagens — processar conteúdo de texto e multipartes
    const compressedBody = (body.messages || []).map((msg) => {
      if (typeof msg.content === "string") {
        originalLength += msg.content.length;
        let compressed = msg.content
          .replace(/[ \t]+/g, " ")
          .replace(/\n{3,}/g, "\n\n")
          .replace(/^\s+|\s+$/gm, "");
        compressedLength += compressed.length;
        return { ...msg, content: compressed };
      }
      // Conteúdo multipartes: percorrer as partes e comprimir apenas as partes de texto
      if (Array.isArray(msg.content)) {
        const newParts = msg.content.map((part) => {
          if (part.type === "text" && typeof part.text === "string") {
            originalLength += part.text.length;
            let compressed = part.text
              .replace(/[ \t]+/g, " ")
              .replace(/\n{3,}/g, "\n\n")
              .replace(/^\s+|\s+$/gm, "");
            compressedLength += compressed.length;
            return { ...part, text: compressed };
          }
          return part; // preservar image_url, tool_use, etc.
        });
        return { ...msg, content: newParts };
      }
      return msg;
    });

    return {
      body: { ...body, messages: compressedBody },
      stats: {
        originalTokens: Math.ceil(originalLength / 4),
        compressedTokens: Math.ceil(compressedLength / 4),
        savingsPercent: originalLength > 0 ? 100 * (1 - compressedLength / originalLength) : 0,
        techniques: ["whitespace-collapse"],
        engineId: "whitespace",
      },
    };
  },

  getConfigSchema() {
    return [
      {
        key: "preserveCodeBlocks",
        type: "boolean",
        label: "Preserve code blocks",
        defaultValue: true,
        description: "Don't touch whitespace inside ```code``` blocks",
      },
    ];
  },

  validateConfig(config) {
    if (config.preserveCodeBlocks !== undefined && typeof config.preserveCodeBlocks !== "boolean") {
      return { valid: false, errors: ["preserveCodeBlocks must be a boolean"] };
    }
    return { valid: true, errors: [] };
  },
};

// Registar globalmente
registerCompressionEngine(whitespaceEngine);
````

### Onde Colocar Motores Personalizados

```
~/.omniroute/compression/engines/my-engine.ts    # Ao nível do utilizador
<project>/compression-engines/my-engine.ts        # Ao nível do projeto (carregado no arranque)
```

Ou carregue-os programaticamente a partir de um plugin:

```ts
// No seu plugin
import {
  registerCompressionEngine,
  unregisterCompressionEngine,
} from "@omniroute/open-sse/services/compression/engines/registry";
import { myEngine } from "./engines/my-engine";

export default definePlugin({
  name: "my-compression-plugin",
  // O SDK do plugin disponibiliza os hooks onRequest / onResponse / onError. Registe o
  // motor quando o módulo do plugin for carregado (ou no primeiro onRequest); anule o registo
  // no seu próprio fluxo de desmontagem.
  onRequest: async (ctx) => {
    registerCompressionEngine(myEngine);
  },
});

// Durante a desmontagem:
// unregisterCompressionEngine("my-engine");
```

### Testar o Seu Motor

Registe o seu motor num plugin ou numa função de arranque. Depois de registado, o motor ficará disponível
no seletor de estratégias através do respetivo `id`. Teste a integração compondo-o num pipeline empilhado:

---

## Criar Pacotes de Idioma

A compressão ao estilo Caveman utiliza **pacotes de regras específicos de cada idioma** para processar bordões, expressões de hesitação e padrões verbosos em cada língua natural. O OmniRoute inclui **6 pacotes de idioma**: `en`, `es`, `fr`, `de`, `ja`, `pt-BR`.

### Estrutura do Pacote

Um pacote de idioma é um diretório de **ficheiros JSON** em `open-sse/services/compression/rules/<language>/`:

```
open-sse/services/compression/rules/
├── en/
│   ├── filler.json          # Saudações, hesitação, cortesia
│   ├── context.json         # Regras de redução de contexto
│   ├── dedup.json           # Regras de eliminação de duplicados
│   ├── structural.json      # Pontuação, formatação
│   └── ultra.json           # Regras de compressão agressiva
├── es/  (mesma estrutura)
├── fr/  (mesma estrutura)
├── de/  (mesma estrutura)
├── ja/  (mesma estrutura)
└── pt-BR/ (mesma estrutura)
```

### Anatomia de uma Regra

Cada regra tem esta estrutura (de `open-sse/services/compression/ruleLoader.ts`):

```ts
interface FileRule {
  name: string; // Nome legível por humanos (kebab-case)
  pattern: string; // Padrão de expressão regular JavaScript
  replacement?: string; // Valor pelo qual substituir a correspondência
  replacementMap?: Record<string, string>; // OU um mapa chave→substituição
  flags?: string; // Modificadores da expressão regular (normalmente "gi")
  context?: "all" | "user" | "system" | "assistant";
  category?: "filler" | "context" | "structural" | "dedup" | "terse" | "ultra";
  minIntensity?: "lite" | "full" | "ultra"; // Ignorar abaixo desta intensidade
  description?: string; // Documentação
}
```

### Exemplo: Adicionar Regras de Bordões em Hindi

```json
{
  "language": "hi",
  "category": "filler",
  "rules": [
    {
      "name": "abertura_cortês",
      "pattern": "\\b(?:नमस्ते|नमस्कार|आदरणीय)\\b[,!\\s]*",
      "replacement": "",
      "context": "all",
      "category": "filler",
      "minIntensity": "lite",
      "description": "Remover aberturas corteses como 'नमस्ते'"
    },
    {
      "name": "bordão_na_verdade",
      "pattern": "\\b(?:असल में|वास्तव में|दरअसल)\\b\\s*",
      "replacement": "",
      "context": "all",
      "category": "filler",
      "minIntensity": "lite",
      "description": "Remover bordões equivalentes a 'na verdade'"
    },
    {
      "name": "pedido_verboso",
      "pattern": "\\b(?:कृपया|कृपया आप|अनुरोध है कि आप)\\b\\s*",
      "replacement": "",
      "context": "all",
      "category": "filler",
      "minIntensity": "full",
      "description": "Remover 'por favor' em hindi"
    }
  ]
}
```

### Validação

Os pacotes de regras são validados em relação a `_schema.json` durante o carregamento. Um pacote com uma estrutura incorreta não será carregado e será registado um erro:

```
RULE_LOADER: o pacote "hi/filler.json" falhou na validação:
  - rules.0.pattern: Expressão regular inválida
  - rules.1.context: deve ser um de [all, user, system, assistant]
```

A validação é executada automaticamente quando um pacote é carregado (em relação a `_schema.json`); um
pacote inválido é rejeitado e o erro acima é registado. Não existe um script
`npm run` separado para a validação de pacotes — carregue o pacote (por exemplo, iniciando o servidor ou
executando o fluxo de compressão) e observe os registos.

### Carregar um Pacote de Idioma Personalizado

```ts
import { loadRulePack } from "omniroute/compression/ruleLoader";

await loadRulePack("./my-custom-rules/hi/filler.json");
```

Em alternativa, coloque-o numa localização reconhecida:

```
~/.omniroute/compression/rules/hi/filler.json  # Ao nível do utilizador
<project>/.compression/rules/hi/filler.json   # Ao nível do projeto
```

### Boas Práticas para Pacotes de Idioma

1. **Comece por `filler`** — estas são as regras com maior impacto
2. **Utilize `minIntensity`** para restringir regras agressivas — protege contra compressão excessiva
3. **Inclua casos de teste** — adicione um array `tests[]` ao JSON para verificar o comportamento
4. **A ordem é importante** — as regras anteriores são aplicadas primeiro; coloque primeiro as regras com maior impacto
5. **Seja prudente com `replacement`** — uma cadeia vazia é normalmente a opção correta; nunca introduza conteúdo novo

### Estratégia de Tradução

Ao localizar pacotes de regras para um novo idioma:

1. **Traduza os nomes das regras** — aparecem na saída de depuração
2. **Adapte os padrões de expressões regulares** — a tradução direta falha frequentemente (os limites das palavras diferem)
3. **Teste com conversas reais** — o pacote deve ser seguro com entradas reais
4. **Respeite as convenções culturais** — os pacotes de japonês, por exemplo, têm mais bordões honoríficos do que os de inglês

---

## Pipelines Empilhados

Um **pipeline empilhado** executa vários motores em sequência, sendo a saída de cada motor encaminhada para o seguinte. É assim que `mode: stacked` funciona internamente.

### Como Funciona o Empilhamento

```
Entrada (10,000 tokens)
        │
        ▼
   ┌──────────┐
   │  Motor   │  prioridade 10
   │  A       │  ──▶ saída: 6,000 tokens (-40%)
   └────┬─────┘
        ▼
   ┌──────────┐
   │  Motor   │  prioridade 50
   │  B       │  ──▶ saída: 2,400 tokens (-60%)
   └────┬─────┘
        ▼
   ┌──────────┐
   │  Motor   │  prioridade 100
   │  C       │  ──▶ saída: 1,200 tokens (-80%)
   └────┬─────┘
        │
        ▼
Saída final (1,200 tokens, ~88% de poupança combinada)
```

Quando `mode: "stacked"` é selecionado, os motores são executados sequencialmente pela ordem especificada no array `pipeline`.
A saída do motor N torna-se a entrada do motor N+1.

### Modos de Compressão

O OmniRoute seleciona **UM modo por pedido** com base na configuração, nos limiares de ativação automática e nas substituições de combinações.
Os modos disponíveis estão definidos em `open-sse/services/compression/types.ts` (tipo `CompressionMode`):

| Modo         | Motores                | Caso de utilização
