# VisionAI - Análise Inteligente de Imagens com IA

Um aplicativo web moderno que utiliza a API Groq com modelos multimodais de visão para análise inteligente de imagens.

## 🚀 Funcionalidades

- **📝 Descrição Detalhada**: Gera descrições completas e contextualizadas das imagens
- **🔤 OCR (Reconhecimento Óptico de Caracteres)**: Extrai texto de imagens, documentos e capturas de tela
- **🎯 Detectar Objetos**: Identifica e lista objetos presentes na imagem
- **📊 JSON Estruturado**: Retorna informações em formato JSON para integração com outros sistemas
- **💬 Pergunta Livre**: Faça qualquer pergunta sobre a imagem em linguagem natural
- **⚡ Processamento Rápido**: Utiliza a infraestrutura Groq para baixa latência
- **🌐 Multilíngue**: Suporte a análises em português e outros idiomas
- **📜 Histórico Local**: Salva suas últimas 5 análises no navegador

## 🛠️ Tecnologias Utilizadas

- **Groq API** - Infraestrutura de inferência rápida para modelos de IA
- **Qwen 3.6 27B** - Modelo multimodal com capacidades de visão
- **Vite** - Build tool moderna e ultra-rápida
- **HTML5/CSS3/JavaScript ES6+** - Stack web padrão

## 📋 Pré-requisitos

- Node.js 20+ 
- Uma chave de API Groq (obtenha em https://console.groq.com)

## 🚀 Instalação e Uso

### 1. Instalar dependências

```bash
npm install
```

### 2. Iniciar servidor de desenvolvimento

```bash
npm run dev
```

### 3. Acessar o aplicativo

Abra seu navegador em `http://localhost:5173`

### 4. Build para produção

```bash
npm run build
```

Os arquivos de produção estarão na pasta `dist/`.

## 📖 Como Usar

1. **Insira sua Chave API Groq**: Cole sua chave API no campo designado (ela será salva localmente)

2. **Faça Upload de uma Imagem**:
   - Arraste e solte uma imagem na área de upload
   - Ou clique para selecionar um arquivo do seu dispositivo
   - Formatos suportados: JPG, PNG, GIF (máximo 20MB)

3. **Escolha o Tipo de Análise**:
   - **Descrever**: Obtenha uma descrição detalhada da imagem
   - **Extrair Texto (OCR)**: Extraia todo o texto visível
   - **Detectar Objetos**: Liste todos os objetos identificados
   - **JSON Estruturado**: Receba dados estruturados em JSON
   - **Pergunta Livre**: Faça sua própria pergunta sobre a imagem

4. **Clique em "Analisar Imagem"** e aguarde o resultado

5. **Consulte o Histórico**: Suas últimas 5 análises ficam salvas para consulta rápida

## 🔑 Obtendo sua Chave API Groq

1. Acesse https://console.groq.com
2. Crie uma conta ou faça login
3. Vá para a seção de API Keys
4. Gere uma nova chave
5. Copie e cole no aplicativo

## 📸 Casos de Uso

- **Acessibilidade**: Gerar descrições de imagens para leitores de tela
- **E-commerce**: Criar descrições automáticas de produtos
- **Documentação**: Extrair texto de documentos digitalizados
- **Análise de Conteúdo**: Identificar objetos e elementos em fotos
- **Integração**: Obter dados estruturados via JSON para outros sistemas

## ⚠️ Limitações

- Tamanho máximo da imagem: 20MB
- O modelo Qwen 3.6 suporta até 5 imagens por requisição
- Cada imagem consome 2048 tokens de entrada

## 📄 Licença

ISC

---

**Desenvolvido com ❤️ usando Groq API e tecnologias web modernas**
