
# 🦖 DinoAR — Realidade Aumentada

## Integrantes

- Guilherme de Oliveira Ferreira
- Rafael Leite Firmino

**Instituição:** Pontifícia Universidade Católica de Minas Gerais — PUC Minas  
**Curso:** Ciência da Computação  
**Ano:** 2026

## 1. Sobre o projeto

O DinoAR é uma aplicação educacional de Realidade Aumentada desenvolvida como atividade complementar do trabalho acadêmico de Realidade Misturada e Realidade Estendida.

Nossa proposta foi desenvolver uma aplicação interativa que possibilitasse a visualização de um dinossauro tridimensional integrado ao ambiente físico por meio da câmera de um smartphone.

Escolhemos o tema dos dinossauros por seu potencial educacional e pela possibilidade de proporcionar uma experiência interativa para diferentes faixas etárias.

## 2. Objetivos

- Desenvolver uma aplicação de Realidade Aumentada.
- Integrar objetos tridimensionais ao ambiente físico.
- Explorar tecnologias de Realidade Estendida.
- Implementar funcionalidades interativas.
- Proporcionar uma experiência educacional acessível.
- Avaliar o funcionamento da aplicação em dispositivos móveis.

## 3. Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| HTML5 | Estrutura da aplicação |
| CSS3 | Interface e estilização |
| JavaScript | Lógica e interatividade |
| A-Frame | Renderização de objetos tridimensionais |
| AR.js | Rastreamento de marcadores |
| WebGL | Renderização gráfica |
| GitHub Pages | Hospedagem da aplicação |

## 4. Funcionalidades

Implementamos as seguintes funcionalidades:

- Reconhecimento do marcador HIRO.
- Exibição de um tiranossauro tridimensional.
- Aumento do tamanho do dinossauro.
- Redução do tamanho do dinossauro.
- Rotação do modelo tridimensional.
- Alteração das cores do dinossauro.
- Painel de informações e curiosidades.
- Restauração das configurações iniciais.
- Indicador de reconhecimento do marcador.
- Interface adaptada para dispositivos móveis.

## 5. Implementação de referência

Utilizamos como referência a documentação oficial do AR.js, especialmente os exemplos de Realidade Aumentada baseada no reconhecimento de marcadores.

A implementação de referência permite posicionar objetos virtuais sobre um marcador identificado pela câmera.

A partir dessa estrutura, elaboramos uma proposta própria de aplicação educacional, substituindo o objeto geométrico convencional por um modelo estilizado de tiranossauro e acrescentando diferentes possibilidades de interação.

### Alterações e melhorias

| Implementação de referência | DinoAR |
|---|---|
| Objeto geométrico simples | Dinossauro tridimensional |
| Tamanho fixo | Controle de escala |
| Orientação fixa | Controle de rotação |
| Cor predefinida | Personalização de cores |
| Sem painel educativo | Informações e curiosidades |
| Sem controles personalizados | Interface interativa |
| Sem restauração personalizada | Botão de restauração |

## 6. Como utilizar

1. Acesse a aplicação pelo navegador do celular.
2. Autorize o acesso à câmera.
3. Abra ou imprima o marcador HIRO.
4. Aponte a câmera para o marcador.
5. Aguarde o reconhecimento da imagem.
6. Explore o dinossauro utilizando os controles disponíveis.

### Acessar a aplicação

[DinoAR — Aplicação online](https://guilherme-oliveira-ferreira.github.io/DinoAR/)

### Marcador HIRO

![Marcador HIRO](https://raw.githubusercontent.com/AR-js-org/AR.js/master/data/images/hiro.png)

O marcador pode ser impresso ou exibido na tela de outro dispositivo.

## 7. Desenvolvimento e otimização

Durante o desenvolvimento, identificamos dificuldades relacionadas ao desempenho da câmera, ao processamento gráfico e ao reconhecimento do marcador em determinados dispositivos.

Para melhorar a experiência, realizamos ajustes na aplicação, incluindo:

- Redução da carga gráfica.
- Otimização da geometria tridimensional.
- Ajustes na resolução da câmera.
- Controle da frequência de rastreamento.
- Desativação de sombras.
- Ajustes no enquadramento da câmera.
- Preservação das funcionalidades interativas.

Essas modificações buscaram melhorar a estabilidade da aplicação sem comprometer sua proposta educacional.

## 8. Testes e resultados

Realizamos testes utilizando dispositivos móveis para verificar o funcionamento da aplicação.

Durante os testes, conseguimos demonstrar o reconhecimento do marcador e a visualização do dinossauro tridimensional integrado à imagem do ambiente físico.

Também identificamos diferenças de desempenho e compatibilidade entre dispositivos, demonstrando a importância da otimização em aplicações WebAR.

O funcionamento da aplicação foi registrado em vídeo para apresentação da atividade acadêmica.

## 9. Estrutura do projeto

    DinoAR/
    ├── index.html
    └── README.md

O arquivo index.html reúne a estrutura, a interface, o modelo tridimensional e a lógica de funcionamento da aplicação.

## 10. Trabalhos futuros

Como possibilidades de evolução do projeto, consideramos:

- Inclusão de novas espécies de dinossauros.
- Implementação de animações.
- Inclusão de efeitos sonoros.
- Desenvolvimento de modelos tridimensionais mais realistas.
- Criação de uma enciclopédia interativa.
- Implementação de Realidade Aumentada sem marcadores.
- Ampliação da compatibilidade entre dispositivos.

## 11. Conclusão

O desenvolvimento do DinoAR possibilitou aplicar na prática os conceitos de Realidade Aumentada, Realidade Misturada e Realidade Estendida estudados durante a disciplina.

Com o projeto, exploramos tecnologias de renderização tridimensional, reconhecimento de marcadores e interação entre elementos físicos e virtuais.

A experiência também permitiu compreender os desafios relacionados ao desempenho, à compatibilidade e à usabilidade de aplicações de Realidade Aumentada.

## 12. Referências

- [AR.js — Documentação oficial](https://ar-js-org.github.io/AR.js-Docs/)
- [AR.js — Marker Based](https://ar-js-org.github.io/AR.js-Docs/marker-based/)
- [A-Frame — Documentação oficial](https://aframe.io/docs/1.6.0/introduction/)
- [GitHub Pages](https://pages.github.com/)
- [MDN Web Docs](https://developer.mozilla.org/)

---

Projeto acadêmico — Ciência da Computação — PUC Minas — 2026.

Guilherme de Oliveira Ferreira e Rafael Leite Firmino.
