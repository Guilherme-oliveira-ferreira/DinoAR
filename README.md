# DinoAR
Aplicação WebAR educacional com modelo de tiranossauro estilizado, construído com primitivas 3D próprias.
 
## Executar
1. Extraia o ZIP. No GitHub crie um repositório público e envie index.html.
2. Settings > Pages > Deploy from a branch > main > / (root) > Save.
3. Abra o endereço HTTPS fornecido pelo GitHub Pages no celular, permita a câmera.
4. Abra ou imprima o marcador HIRO: https://raw.githubusercontent.com/AR-js-org/AR.js/master/data/images/hiro.png
5. Aponte a câmera para o marcador e experimente os seis controles.

Internet necessária para carregar as bibliotecas. Para teste local no computador: python -m http.server 8000 e abra http://localhost:8000. No celular use HTTPS. Não foi realizado teste físico de câmera nesta entrega.

## Referência e alterações
AR.js, exemplo básico de rastreamento de marcador: https://ar-js-org.github.io/AR.js-Docs/marker-based/ ; https://github.com/AR-js-org/AR.js/blob/master/aframe/examples/marker-based/basic.html
A-Frame: https://aframe.io/docs/1.6.0/introduction/
O exemplo de referência ancora conteúdo virtual no marcador HIRO. A adaptação substitui a geometria simples por um dinossauro composto de primitivas, acrescenta escala, rotação, troca de cores, restauração, painel educativo e mensagens de detecção. HTML, CSS e JavaScript.

## Evidências para o relatório
Registre capturas reais da câmera com marcador detectado, modelo original, modelo redimensionado e modelo com outra cor. Não confunda a visualização de um modelo isolado com RA.
