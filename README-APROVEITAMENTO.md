# Software de Aproveitamento de Chapas

Sistema completo para otimização de corte de chapas, desenvolvido para minimizar desperdício de material e maximizar o aproveitamento.

## 📋 Funcionalidades

### ✨ Principais Recursos

- **Interface Intuitiva**: Design moderno e responsivo
- **Algoritmo de Otimização**: Utiliza algoritmo Guillotine Cut com First Fit Decreasing Height
- **Visualização Gráfica**: Representação visual em tempo real do aproveitamento
- **Rotação Automática**: Tenta rotacionar peças automaticamente para melhor encaixe
- **Múltiplas Chapas**: Calcula automaticamente quantas chapas são necessárias
- **Estatísticas Detalhadas**: Percentual de aproveitamento, desperdício, peças encaixadas
- **Exportação**: Funcionalidade de impressão/PDF do resultado

### 🎯 Características Técnicas

- **100% Client-Side**: Funciona completamente no navegador
- **Sem Dependências**: Apenas HTML, CSS e JavaScript puro
- **Responsivo**: Adapta-se a diferentes tamanhos de tela
- **Performance**: Processamento rápido e eficiente

## 🚀 Como Usar

### 1. Abrir o Software

Abra o arquivo `aproveitamento-chapas.html` em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).

### 2. Configurar a Chapa

Na seção "Dimensões da Chapa":
- **Largura**: Defina a largura da chapa (padrão: 2440mm)
- **Altura**: Defina a altura da chapa (padrão: 1220mm)
- **Espessura**: Defina a espessura (informativo)

### 3. Adicionar Peças

Na seção "Adicionar Peça":
1. Digite a largura da peça
2. Digite a altura da peça
3. Defina a quantidade (se quiser múltiplas peças iguais)
4. Opcionalmente, dê um nome descritivo (ex: "Tampa", "Lateral")
5. Clique em "Adicionar Peça"

### 4. Calcular Aproveitamento

Após adicionar todas as peças:
1. Clique no botão "🎯 Calcular Aproveitamento"
2. O sistema irá:
   - Organizar as peças de forma otimizada
   - Rotacionar peças quando necessário
   - Calcular quantas chapas são necessárias
   - Gerar visualização gráfica
   - Mostrar estatísticas detalhadas

### 5. Visualizar Resultados

O sistema exibe:
- **Visualização Gráfica**: Desenho das peças posicionadas na chapa
- **Taxa de Aproveitamento**: Percentual de uso efetivo da chapa
- **Desperdício**: Área total desperdiçada em mm²
- **Peças Encaixadas**: Quantidade de peças que couberam
- **Chapas Necessárias**: Número de chapas para todas as peças

### 6. Exportar Resultados

Clique em "📄 Exportar PDF" para gerar uma impressão do resultado.

## 🔧 Algoritmo de Otimização

### Guillotine Cut Algorithm

O software utiliza uma variação do algoritmo **Guillotine Cut** combinado com **First Fit Decreasing Height**:

1. **Ordenação**: Peças são ordenadas por área (maior primeiro)
2. **Níveis**: A chapa é dividida em níveis horizontais
3. **Encaixe**: Cada peça é colocada no primeiro nível onde couber
4. **Rotação**: Se não couber, tenta rotacionar 90°
5. **Nova Chapa**: Se não couber mesmo rotacionada, usa nova chapa

### Vantagens

- ✅ Rápido e eficiente
- ✅ Bom aproveitamento (geralmente 70-90%)
- ✅ Implementação simples e confiável
- ✅ Funciona bem para cortes guilhotinados

### Limitações

- ⚠️ Não é solução ótima (problema NP-difícil)
- ⚠️ Funciona melhor com cortes retos (guilhotina)
- ⚠️ Não considera padrões de corte CNC complexos

## 📊 Exemplos de Uso

### Exemplo 1: Móveis Planejados

**Chapa**: 2750mm × 1850mm (MDF)

**Peças**:
- 4x Prateleiras: 800mm × 300mm
- 2x Laterais: 2000mm × 400mm
- 1x Fundo: 1600mm × 800mm
- 4x Portas: 700mm × 600mm

**Resultado Esperado**: ~75-85% de aproveitamento

### Exemplo 2: Peças Metálicas

**Chapa**: 2440mm × 1220mm (Chapa de Aço)

**Peças**:
- 6x Quadrados: 500mm × 500mm
- 8x Retângulos: 300mm × 200mm
- 4x Tiras: 1000mm × 100mm

**Resultado Esperado**: ~80-90% de aproveitamento

## 🎨 Interface

### Cores e Design

- **Gradiente Principal**: Roxo (#667eea) para Magenta (#764ba2)
- **Background**: Branco com cards em cinza claro
- **Peças**: 10 cores diferentes para fácil identificação
- **Estatísticas**: Cards destacados com gradiente

### Responsividade

- **Desktop**: Layout em 2 colunas (sidebar + canvas)
- **Mobile/Tablet**: Layout em 1 coluna (empilhado)

## 🔍 Dicas para Melhor Aproveitamento

1. **Agrupe Peças Similares**: Peças de tamanhos parecidos tendem a encaixar melhor
2. **Margens de Corte**: Lembre-se de adicionar margem para a serra (geralmente 3-5mm)
3. **Direção da Fibra**: Para madeira, considere a direção da fibra manualmente
4. **Teste Diferentes Ordens**: Às vezes adicionar peças em ordem diferente melhora o resultado
5. **Múltiplas Chapas**: Para grandes quantidades, considere dividir em lotes

## 🛠️ Personalizações Possíveis

### Modificar Cores das Peças

No código JavaScript, localize o array `colors`:

```javascript
const colors = [
    '#FF6B6B', '#4ECDC4', '#45B7D1', // ... suas cores
];
```

### Ajustar Dimensões Padrão

Modifique os valores no HTML:

```html
<input type="number" id="sheetWidth" value="2440">
<input type="number" id="sheetHeight" value="1220">
```

### Adicionar Margem de Corte

No algoritmo, adicione margem em cada peça:

```javascript
const margin = 5; // 5mm de margem
const w = piece.width + margin;
const h = piece.height + margin;
```

## 📱 Compatibilidade

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Opera 76+

## 🐛 Solução de Problemas

### Peças Não Estão Sendo Encaixadas

**Problema**: Peças maiores que a chapa
**Solução**: Verifique se as dimensões das peças são menores que a chapa

### Baixo Aproveitamento

**Problema**: Taxa de aproveitamento abaixo de 60%
**Possíveis Causas**:
- Peças muito diferentes em tamanho
- Muitas peças pequenas
- Dimensões incompatíveis

**Soluções**:
- Agrupe peças similares
- Considere usar chapas de tamanhos diferentes
- Revise as dimensões das peças

### Visualização Distorcida

**Problema**: Canvas não mostra corretamente
**Solução**: Redimensione a janela do navegador ou atualize a página

## 📝 Melhorias Futuras

- [ ] Margem de corte configurável
- [ ] Salvar/Carregar projetos (JSON)
- [ ] Múltiplos tamanhos de chapas simultaneamente
- [ ] Etiquetas nas peças com códigos de barras
- [ ] Exportação para DXF/SVG
- [ ] Cálculo de custos de material
- [ ] Histórico de projetos
- [ ] Algoritmos adicionais (Genetic Algorithm, Simulated Annealing)

## 📄 Licença

Software livre para uso comercial e pessoal.

## 🤝 Contribuições

Sugestões e melhorias são bem-vindas!

---

**Desenvolvido com ❤️ para otimizar seu trabalho**
