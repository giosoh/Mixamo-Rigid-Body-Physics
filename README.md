# Mixamo Physics

Addon para Blender que adiciona física de saia, capa e cabelo a personagens com rig do Mixamo, sem montar rigid bodies à mão.

## Objetivo

O addon prende rigid bodies (corpos rígidos) aos bones, liga esses corpos com joints (juntas) com mola e define, para cada corpo, se ele segue a animação (collider) ou se é simulado.

Na prática, o addon faz quatro coisas:

- Adiciona ao rig do Mixamo chains (correntes) de bones extras a partir de presets: saia, capa, cabelo solto, rabo de cavalo e twin tails.
- Calcula os weights (pesos de deformação) da roupa para esses bones, com prévia por cores.
- Cria os colliders do corpo e os corpos simulados das chains, ligados por joints.
- Simula e grava o resultado em keyframes (bake).

## Conceitos

Cada rigid body tem um papel, e o papel define se ele segue o bone ou se é simulado. Para ver as cores no viewport, abra Viewport Shading e escolha **Color → Object**.

- **Collider** (azul): segue o bone do corpo e empurra as chains. Não é simulado.
- **Pin** (verde): primeiro segmento de cada chain. Segue o bone e prende a chain no corpo.
- **Physics** (laranja): simulado. O bone copia posição e rotação do corpo.
- **Physics + Bone** (laranja): simulado. O bone copia só a rotação e mantém a posição do parent.
- **Collider desligado** (cinza): collider de mão ou antebraço sem colisão (opção Arms).

Os outros elementos:

- **Joint**: liga dois corpos da mesma chain. É um Rigid Body Constraint do tipo Generic Spring (junta com mola), com o movimento linear travado e a rotação limitada por swing (balanço) e twist (torção).
- **Side link**: liga corpos de chains vizinhas, para manter a forma da saia, da capa ou das mechas.
- **Collision groups**: o addon usa as collision collections do Blender. Os colliders ficam nas collections 0, 1 e 2, e as chains alternam entre 1 e 2. Assim, chains vizinhas não colidem entre si, mas todas colidem com o corpo.
- **Onde ficam**: todos os objetos de física ficam na collection `MPK_<nome do armature>` do Outliner. Os nomes começam com `MPK_col_`, `MPK_pin_`, `MPK_rb_`, `MPK_jt_` e `MPK_lk_`.

## Instalação

Requisitos: Blender 4.2 ou mais novo (testado no 5.1) e um personagem com rig do Mixamo, importado por FBX.

1. Abra **Edit → Preferences → Get Extensions**.
2. Clique na setinha ⌄ no canto superior direito e escolha **Install from Disk…**.
3. Selecione o arquivo `.zip` do addon.
4. Em **Add-ons**, confira se **Mixamo Physics** está ativado.
5. No viewport, aperte **N** e abra a aba **Mixamo Physics**.

Para atualizar, instale o zip novo por cima. Se aparecerem duas abas, feche o Blender, apague a pasta `mixamo_physics_kit` em `~/Library/Application Support/Blender/5.1/extensions/user_default/` (no Finder, Cmd + Shift + G) e instale de novo.

## Passo a passo

O painel segue a ordem do trabalho: escolher o armature, adicionar as chains, ajustar os weights, criar os rigid bodies e simular.

### 1. Armature

1. No campo do topo, escolha o armature do Mixamo.
2. Confira a mensagem **Mixamo · 'mixamorig:'**. O addon detecta sozinho os prefixos `mixamorig:`, `mixamorig1:` ou nenhum prefixo.
3. Antes de seguir, selecione o armature, aperte N e veja se o campo **Scale** não está amarelo ou verde. Se estiver, clique com o botão direito e escolha **Clear Keyframes**. Escala animada desalinha os bones dos rigid bodies.

### 2. Chains

1. Escolha um preset no menu e ajuste os valores:
   - **Chains**: quantas correntes lado a lado. Com 0, usa o padrão do preset. Não aparece em Twin tails, que tem sempre duas.
   - **Segments**: quantos bones em cada corrente.
   - **Length**: multiplica o comprimento padrão.
2. Clique em **＋**. Os bones novos entram no armature, na bone collection `MPK <nome>`, e a chain aparece na lista.
3. Para cabelo, rabo ou acessórios que já têm bones, selecione os bones em Pose Mode e clique no ícone de bone ao lado da lista. Cada bone selecionado cujo parent não está selecionado vira o começo de uma corrente.
4. Para ajustar a posição dos bones, clique em **Edit chains**. O addon entra em Edit Mode e trava a seleção dos bones do Mixamo. O ícone de cursor ao lado libera só a chain ativa. Clique de novo para sair.
5. Para apagar uma chain, selecione-a na lista e clique em **−**.

A chain selecionada na lista é a que vale para Weights e para Dynamics.

### 2.1 Weights

1. Em **Mesh**, escolha a malha da roupa ou do cabelo.
2. Defina a **Area** afetada:
   - **Selection**: selecione a peça em Edit Mode (L em cima dela seleciona a peça inteira) e clique.
   - **Auto**: pega os vértices perto dos bones da chain.
   - **All**: a malha inteira.
3. Escolha o algoritmo:
   - **Grade de correntes**: o padrão, ideal para saia, capa e cabelo.
   - **Distância suave**: para formas que não seguem uma grade.
   - **Bone Heat (Blender)**: o automatic weights do Blender, só com os bones da chain. Onde ele falha, usa a distância.
4. Ligue **Preview**. Cada bone aparece com uma cor, o cinza claro mostra o que continua com os pesos do corpo e o cinza escuro mostra o que está fora da área.
5. Clique em **Apply**. O addon grava os vertex groups e adiciona o Armature Modifier, se ele não existir.
6. Para sair da prévia de cores, clique no ícone de esfera ao lado de Preview.

Em **Avançado** ficam os ajustes finos, a pintura da área à mão e o botão para inspecionar o resultado no Weight Paint.

### 3. Rigid Bodies

O cabeçalho mostra quantos colliders e quantos corpos de chain existem.

#### 3.1 Colliders

1. Ajuste **Scale** se os colliders ficarem finos ou grossos demais para o personagem.
2. Clique em **Criar**. Aparecem cápsulas e esferas no quadril, tronco, pescoço, cabeça, braços, mãos e pernas.
3. Em **Arms**, escolha quais partes do braço colidem: **Braço inteiro**, **Sem mão** ou **Sem mão + antebraço**. A mudança vale na hora.

#### 3.2 Dynamics

1. Selecione a chain na lista do painel 2.
2. Ajuste os parâmetros principais: **Mode**, **Pin root**, **Side links**, **Loop**, **Mass**, **Stiffness** e **Swing**.
3. Clique em **Build**. O addon cria os rigid bodies e os joints de todas as chains no frame inicial da cena.
4. Depois de mudar qualquer parâmetro, clique em **Build** de novo.

### 4. Simulation

1. Dê play na timeline a partir do frame inicial. As chains balançam e batem nos colliders.
2. **On/Off** liga e desliga a física, útil para posar o personagem sem simulação.
3. **Show/Hide** esconde os rigid bodies no viewport sem parar a simulação.
4. **Bake** grava a simulação como keyframes nos bones das chains e desliga a física.
5. **Clear** apaga os corpos das chains. **Clear all** apaga também os colliders.

## Referência

### Presets

O tamanho de cada preset é calculado pelas proporções do personagem, então funciona em qualquer escala de importação.

- **Saia curta**: presa em `Hips`, 8 chains × 4 segments, comprimento 0.38 × perna. Anel elíptico em volta do quadril, abrindo 22°.
- **Saia longa**: presa em `Hips`, 12 × 6, comprimento 0.9 × perna. Anel elíptico, abrindo 12°.
- **Capa curta**: presa em `Spine2`, 5 × 4, comprimento 1.0 × tronco. Linha atrás dos ombros.
- **Capa longa**: presa em `Spine2`, 7 × 7, comprimento 2.0 × tronco. Linha atrás dos ombros.
- **Cabelo solto / Rabo de cavalo**: preso em `Head`, 5 × 5, comprimento 0.8 × tronco. Arco atrás da cabeça. Com 1 chain, vira rabo de cavalo, saindo mais alto.
- **Twin tails / Pigtails**: preso em `Head`, 2 × 6, comprimento 1.0 × tronco. Duas chains espelhadas nas laterais, com nomes `.L` e `.R`.

### Parâmetros de Dynamics

- **Mode**: Physics faz o bone copiar posição e rotação; Physics + Bone, só a rotação. Physics + Bone é mais estável.
- **Pin root**: o primeiro segmento segue o bone, sem simulação. Deixe ligado para cintura e ombros.
- **Side links**: joints entre chains vizinhas. Ligado para saia, capa e cabelo solto.
- **Loop**: liga a última chain à primeira. Só para saias.
- **Mass**: massa de cada corpo. As pontas recebem metade. Mais leve fica mais solto.
- **Stiffness**: força da mola que puxa de volta para a pose inicial. Mais alto fica mais rígido.
- **Swing**: quanto cada segmento pode balançar, em graus. Menor dá menos movimento.
- **Radius** (Avançado): multiplica a espessura dos corpos. Aumente se a chain atravessar o corpo.
- **Twist** (Avançado): quanto cada segmento pode torcer no próprio eixo. Use valores baixos, de 5° a 10°.
- **Damping** (Avançado): amortecimento da mola e do movimento. Mais alto faz parar de balançar mais rápido.

### Parâmetros de Weights (Avançado)

- **Nitidez entre correntes**: maior faz cada chain dominar a sua faixa; menor mistura mais as chains.
- **Transição nas juntas**: quanto um bone invade o vizinho ao longo da chain.
- **Potência**: no método por distância, maior faz o peso cair mais rápido.
- **Transição no topo**: parte do comprimento que se mistura com os pesos do corpo (`Hips`, `Spine2`, `Head`). Com 0, substitui tudo.
- **Suavizar** e **Força da suavização**: quantas vezes e com que força os pesos são misturados com os dos vértices vizinhos.
- **Máx. influências**: quantos bones podem afetar cada vértice.
- **Ignorar pesos abaixo de**: remove pesos muito pequenos.
- **Alcance**: distância usada pela área Auto.

## Problemas comuns

- **O tamanho do personagem volta ao mudar de frame.** A escala do armature tem keyframes. Clique com o botão direito no campo Scale e escolha Clear Keyframes.
- **O rig quebra depois de mudar a escala.** A escala foi aplicada (Ctrl+A) num rig com animação, ou a malha foi escalada sem o armature. Escale só o armature, em Object Mode, e não aplique a escala.
- **Os bones das chains apontam para o lugar errado.** A escala mudou depois do Build. Clique em Clear, depois 3.1 Criar e depois Build.
- **A chain atravessa o corpo.** Faltam colliders ou os corpos são finos demais. Crie os colliders em 3.1 e aumente Radius ou o Scale dos colliders.
- **A simulação treme ou explode.** Os corpos começam encostados nos colliders, ou a mola está forte demais. Baixe Stiffness e aumente Damping e os substeps no Rigid Body World, na aba Scene.
- **Tranco no começo da animação.** A primeira pose está longe do T-pose. Deixe alguns frames de margem antes da animação começar.
- **Os bones do Mixamo continuam travados.** Você saiu do Edit Mode com Tab, sem desligar Edit chains. Clique em Edit chains de novo.
- **Bones criados com extrude não simulam.** Eles não entraram em nenhuma chain. Selecione a chain inteira e use o ícone de bone ao lado da lista.
- **O viewport ficou colorido.** A prévia de weights continua ativa. Clique no ícone de esfera ao lado de Preview.

## Licença

GPL-3.0-or-later.
