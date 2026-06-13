# Banana Aim Trainer

## Integrantes

- Nome Completo do Aluno 1
- Nome Completo do Aluno 2

## Descrição do Projeto

O projeto consiste em um jogo de treino de mira em primeira pessoa inspirado em aim trainers como Aim Lab.

O jogador pode se movimentar livremente pelo cenário utilizando os controles padrão de FPS. A arma utilizada é uma banana, que dispara através de Raycast e destrói os alvos espalhados pelo mapa.

Além dos alvos, existem lasers posicionados pelo cenário. Caso o jogador seja detectado por um desses lasers, a cena é reiniciada.

Também é possível lançar bombas pressionando a tecla **E**, instanciando um prefab que é lançado na direção da mira.

## Sumário

- [Descrição da Cena](#descrição-da-cena)
- [Raycasts Utilizados](#raycasts-utilizados)
- [Prefabs e Objetos](#prefabs-e-objetos)
- [Desenvolvimento](#desenvolvimento)
- [Referências](#referências)

---

# Descrição da Cena

A cena é composta por uma área de treino contendo alvos e obstáculos.

O jogador controla um personagem em primeira pessoa e deve acertar os alvos utilizando a banana. A mira permanece fixa no centro da tela, já que o cursor fica bloqueado durante a execução do jogo.

Durante a movimentação, o jogador precisa evitar os lasers espalhados pelo cenário. Se um laser detectar o jogador, a fase é reiniciada.

Também existe a possibilidade de lançar bombas para atingir alvos ou interagir com objetos do cenário.

---

# Raycasts Utilizados

## 1. Disparo da Banana

Ao clicar com o botão esquerdo do mouse, um Raycast é disparado a partir do centro da câmera.

Quando o raio atinge um alvo:

- O alvo é destruído.
- O jogador recebe feedback visual da colisão.

## 2. Laser Detector

Os lasers utilizam Raycast para verificar constantemente se existe um objeto com a tag **Player** à sua frente.

Quando o jogador é detectado:

- A cena atual é reiniciada.
- O jogador retorna ao início da fase.

## 3. Direcionamento da Bomba

Ao pressionar a tecla **E**, uma bomba é criada através de um Prefab.

O Raycast da câmera é utilizado para definir a direção do lançamento, permitindo que a bomba seja arremessada para onde o jogador está mirando.

---

# Prefabs e Objetos

## Prefabs

### Bomba

Prefab instanciado ao pressionar a tecla **E**.

Utilizado para criar projéteis durante a execução do jogo.

### Alvos

Objetos que podem ser destruídos pelos disparos da banana.

### Laser

Objeto responsável pela detecção do jogador.

---

## Objetos Primitivos

Foram utilizados objetos primitivos da Unity para construção de partes do cenário e dos alvos de teste:

- Cube
- Sphere
- Plane


Materiais diferentes foram aplicados para facilitar a identificação dos objetos durante o jogo.

---

# Desenvolvimento

O projeto foi desenvolvido utilizando Unity e C#.

Os principais conceitos utilizados foram:

- Controle de personagem em primeira pessoa.
- Raycasts para detecção de colisões.
- Instanciação de Prefabs.
- Reinicialização de cena.
- Aplicação de materiais em objetos.
- Utilização de tags para identificação de objetos.

O controle de versão foi realizado através do Unity Version Control.

---

# Referências

Documentação oficial da Unity:

- https://docs.unity3d.com/ScriptReference/Physics.Raycast.html
- https://docs.unity3d.com/ScriptReference/Object.Instantiate.html
- https://docs.unity3d.com/ScriptReference/SceneManagement.SceneManager.html
- https://docs.unity3d.com/ScriptReference/Cursor-lockState.html

Assets utilizados:

- https://assetstore.unity.com/packages/3d/characters/modular-first-person-controller-189884