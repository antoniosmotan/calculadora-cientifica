# Calculadora Científica

Aplicativo Android de calculadora científica, 100% offline, em português, com visual azul-marinho/grafite e layout estático pensado para uso rápido no celular — sem rolagem, sem anúncios e sem coleta de dados.

**Versão atual: 2.0** (`versionCode 2`, pacote `com.antonio.calculadoracientifica`, Android 7.0+ / API 24+)

## Funcionalidades

- **Aritmética e álgebra** — operações básicas, potências, raízes, frações e constantes (π, e)
- **Trigonometria** — seno, cosseno, tangente e inversas, em graus ou radianos, com tecla SHIFT para funções secundárias
- **Logaritmos e exponenciais** — log, ln, 10ˣ, eˣ
- **Estatística** — média, desvio-padrão e operações sobre conjuntos de valores
- **Matrizes** — operações matriciais básicas
- **Gráficos** — plotagem de funções
- **Conversão de unidades** — comprimento, massa, temperatura e outras grandezas do dia a dia
- **Histórico** — registro dos cálculos recentes para consulta e reaproveitamento

## Como instalar

Baixe o arquivo `calculadora-cientifica.apk` na aba **Releases** deste repositório e abra no Android para instalar.

> **Aviso sobre o Play Protect:** o APK é **autoassinado** pelo autor e não é distribuído pela Google Play. Por isso, o Android pode exibir um alerta do Play Protect ou pedir permissão para instalar de fonte desconhecida. Isso é esperado para aplicativos instalados fora da loja oficial. O app funciona totalmente offline e não solicita acesso a rede, contatos, localização ou arquivos pessoais.

## Tecnologias

- Interface e lógica da calculadora em **HTML, CSS e JavaScript** (`app/src/main/assets/calculadora.html`), sem dependências externas
- Casca Android nativa mínima em **Java** (`MainActivity.java`), que carrega a interface em uma WebView
- Sem bibliotecas de terceiros e sem chamadas de rede: tudo roda no aparelho

## Estrutura do repositório

```
app/src/main/
├── AndroidManifest.xml
├── assets/
│   └── calculadora.html        # interface + lógica completa
├── java/com/antonio/calculadoracientifica/
│   └── MainActivity.java       # Activity Android (WebView)
└── res/values/strings.xml
```

## Sobre a autoria

Projetado e construído **com assistência de IA (Muse)**, com decisões de produto, testes e iterações do autor, Antonio Soares Mota Neto. O projeto faz parte da sua transição da gestão comercial para a área de Dados e IA — dirigir ferramentas de IA com critério também é a competência que ele está construindo.

## Licença

[MIT](LICENSE) — uso, cópia e modificação livres, mantendo o aviso de copyright.
