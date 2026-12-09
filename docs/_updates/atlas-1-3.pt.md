---
update_product: atlas
lang: pt
version: "Atlas 1.3"
date: 2026-11-26
permalink: /pt/atlas/updates/1-3/
title: "Atlas 1.3: Conseguimos Soldar Esta Obra? Verificação de Projeto, Desenhos de Juntas e Mais | Elenchon Atlas"
heading: "Atlas 1.3: conseguimos soldar esta obra?"
description: "O Atlas 1.3 traz a Verificação de projeto: liste as juntas de que uma obra precisa e veja que WPQR e que WPS cobrem cada uma, e que soldadores estão qualificados para a soldar. E ainda desenhos de juntas na WPS, um mapa de cobertura, um código QR no cartão do soldador, e operadores de soldadura e pessoal de END."
summary: "Verificação de projeto: as juntas de que uma obra precisa, verificadas contra os WPQR e as qualificações de soldadores que já guarda no Atlas. E ainda desenhos de juntas na WPS, um mapa de cobertura, um código QR no cartão do soldador, e operadores de soldadura e pessoal de END."
image: "/static/updates/pt/atlas-1-3-project.webp"
chip: "Novo no Atlas 1.3: Verificação de projeto, conseguimos soldar esta obra?"
en_url: "/atlas/updates/1-3/"
pt_url: "/pt/atlas/updates/1-3/"
es_url: "/es/atlas/updates/1-3/"
---
<div class="update-lead">
    <p>Quando chega uma obra nova, alguém tem de responder a uma pergunta antes de tudo: conseguimos soldar isto? Em que WPQR assenta cada junta, há uma WPS para ela, e quem na oficina tem uma qualificação em vigor para a soldar. Até agora, essa resposta vinha de uma folha de cálculo, de um dossiê e da memória de alguém.</p>
    <p>O Atlas 1.3 responde a partir do que já guarda no Atlas. Liste as juntas de que uma obra precisa e cada uma é verificada contra os seus WPQR e as qualificações dos seus soldadores enquanto escreve, com um desenho da junta e um relatório que pode entregar a quem precisar.</p>
</div>

<ul class="update-highlights">
    <li><a href="#verificacao"><span class="hl-title">Verificação de projeto</span>As juntas de que uma obra precisa, e aquilo para que está coberto.</a></li>
    <li><a href="#mapa"><span class="hl-title">Mapa de cobertura</span>Tudo o que os seus WPQR, ou os seus soldadores, cobrem, com as falhas assinaladas.</a></li>
    <li><a href="#desenhos"><span class="hl-title">Desenhos de juntas</span>Feitos a partir dos valores que introduz, na WPS e no seu formulário impresso.</a></li>
    <li><a href="#em-conjunto"><span class="hl-title">Editar uma WPS em conjunto</span>Veja quem mais está nela, acompanhe ou junte-se, sem nunca se sobreporem.</a></li>
    <li><a href="#qr"><span class="hl-title">Código QR no cartão</span>Leia um cartão e veja as qualificações dessa pessoa tal como estão hoje.</a></li>
    <li><a href="#operadores"><span class="hl-title">Operadores e pessoal de END</span>No mesmo quadro, com os mesmos lembretes.</a></li>
</ul>

## Verificação de projeto {#verificacao}

A **Verificação de projeto** é uma nova secção do Atlas, ao lado da Biblioteca e das Qualificações. Tem três partes: Projetos, o Planeador de juntas e o Mapa de cobertura.

### Projetos

Um projeto é a lista de juntas de que uma obra precisa: as doze juntas de um reservatório sob pressão, por exemplo. Para cada junta, introduz o que leria no desenho: topo a topo ou de ângulo, chapa ou tubo, o material de base e o grupo, a espessura, o diâmetro exterior, a posição, e uma linha por processo com os seus passes (raiz, enchimento, acabamento), o material de adição e o depósito. O gás, o pré-aquecimento, a temperatura entre passes e o TTPS também lá estão, para quando os quiser verificar. As unidades são milímetros ou polegadas, junta a junta.

Cada junta recebe uma de cinco respostas:

- **Pronto:** um WPQR cobre-a, e pelo menos um soldador tem uma qualificação em vigor para ela.
- **Coberto, ninguém qualificado:** um WPQR cobre-a, mas a qualificação em vigor de nenhum soldador a cobre.
- **Verificar:** há algo que precisa do juízo de uma pessoa, e o Atlas diz o quê.
- **Não coberto:** nenhum dos seus WPQR a cobre.
- **Sem dados:** ainda não há o suficiente introduzido para a verificar.

Abra uma junta para ver porquê: que WPQR cobre cada processo e que WPS assentam nesses WPQR, os soldadores qualificados para ela com as datas de *válido até* e da próxima confirmação e, quando não há nenhum, os soldadores mais próximos e o que falta a cada um.

**Uma equipa pode soldá-la.** Uma junta com dois processos é muitas vezes dividida: um soldador faz a raiz em TIG, outro o enchimento em MAG. Quando nenhum soldador tem os dois, o Atlas verifica cada parte por si e mostra quem a pode soldar: *141 raiz: Tiago · 135 enchimento: Marco*. A junta fica Pronta quando cada parte tem alguém.

<figure class="app-figure app-figure-wide update-figure">
    <button type="button" class="app-figure-frame app-figure-zoom" data-zoomable aria-label="Ampliar: um projeto com uma junta aberta">
        <img src="/static/updates/pt/atlas-1-3-project.webp" width="1600" height="1000" loading="lazy" decoding="async" alt="O projeto Reservatório sob pressão V-101: 12 juntas com o seu estado, WPQR e número de soldadores qualificados, e a junta J-01 aberta: Pronto, 135 sobre o MER-WPQR-2401, as WPS sobre esse WPQR, o desenho da junta e seis soldadores com as datas de validade e da próxima confirmação">
    </button>
    <figcaption>Um projeto de doze juntas, com uma aberta: o WPQR em que assenta, as WPS sobre esse WPQR, e quem a pode soldar.</figcaption>
</figure>

### Planeador de juntas

O **Planeador de juntas** serve para experimentar uma junta antes de haver obra: o pedido de um cliente, uma junta que está a ponderar. A resposta atualiza-se enquanto escreve. Guarde as que valem a pena na sua **Lista curta**, que mais ninguém vê, e passe-as para um projeto quando a obra chegar.

### O relatório do projeto

**Exportar** imprime o projeto em PDF ou Excel: uma tabela com todas as juntas, o resultado, os WPQR e o número de soldadores qualificados, e depois uma secção por junta com o que foi introduzido, o seu desenho, o WPQR e a WPS em que assenta e os soldadores que a podem soldar. Juntas iguais partilham uma só secção, por isso uma obra de 40 juntas fica com cerca de 20 páginas, e não 41. O relatório sai em português, inglês ou espanhol, com as etiquetas opcionalmente numa segunda língua ao lado, para um cliente estrangeiro.

<figure class="app-figure app-figure-wide update-figure">
    <button type="button" class="app-figure-frame app-figure-zoom" data-zoomable aria-label="Ampliar: o relatório do projeto">
        <img src="/static/updates/pt/atlas-1-3-report.webp" width="1600" height="692" loading="lazy" decoding="async" alt="A primeira página do relatório do projeto: resumo e uma tabela com todas as juntas, o resultado, o WPQR e o número de soldadores qualificados; ao lado, a secção da J-01 com o que foi introduzido, o desenho da junta, o procedimento e os soldadores">
    </button>
    <figcaption>O relatório do projeto: todas as juntas numa tabela, e depois uma secção por junta com o desenho e os soldadores.</figcaption>
</figure>

### Valores mesmo à beira de um limite

Um valor convertido de polegadas pode ficar uma fração além de um limite: 3/8 in são 9,525 mm, contra um limite de 9,5 mm. Há duas formas reconhecidas de comparar um valor com um limite (ASTM E29): exatamente, ou arredondado ao último algarismo do limite. Quando as duas não coincidem, o Atlas mostra ambas e deixa a decisão consigo: **Aceitar com arredondamento E29** ou **Manter como fora**, registado na junta com o seu nome. Também pode aceitar todas de uma vez num projeto. Um administrador pode definir que são aceites automaticamente, em **Definições → Verificação de projeto**. Um valor escrito em milímetros é sempre comparado exatamente, tal como foi escrito.

## Mapa de cobertura {#mapa}

O **Mapa de cobertura** faz a mesma pergunta pelo outro lado: não "conseguimos soldar esta junta?", mas "o que conseguimos soldar, ao todo, e onde estão as falhas?".

Escolha **Procedimentos (WPQR)** ou **Soldadores**, depois um processo, topo a topo ou de ângulo, chapa ou tubo e, se quiser, um grupo de material ou uma posição. O mapa cruza a espessura com o diâmetro exterior (tubo) ou com a posição (chapa) e dá uma cor a cada célula: sem cobertura, coberto uma vez, coberto mais de uma vez, ou uma pessoa decide. Clique numa célula para ver o que a cobre ou, numa falha, o WPQR mais próximo e o que fica de fora. As faixas são cortadas nos limites que a sua própria biblioteca indica, e as faixas que não mudam nada são juntadas, para o mapa se manter legível. Pode exportá-lo em Excel ou PDF.

<figure class="app-figure app-figure-wide update-figure">
    <button type="button" class="app-figure-frame app-figure-zoom" data-zoomable aria-label="Ampliar: o mapa de cobertura">
        <img src="/static/updates/pt/atlas-1-3-coverage-map.webp" width="1600" height="638" loading="lazy" decoding="async" alt="Mapa de cobertura do processo 135, topo a topo em chapa: faixas de espessura contra as posições PA, PB, PC, PF e H-L045, cada célula sem cobertura, coberta uma vez ou coberta mais de uma vez; a célula PF, 30–40 mm, está selecionada e mostra que não está coberta, com o WPQR mais próximo, MER-WPQR-2401, e porquê">
    </button>
    <figcaption>Processo 135 em chapa, espessura contra posição. Uma falha selecionada: o WPQR mais próximo e o que fica de fora.</figcaption>
</figure>

## Desenhos de juntas {#desenhos}

O Atlas passa a desenhar juntas: um desenho limpo feito a partir dos valores que introduz, atualizado enquanto escreve. É o mesmo desenho na Verificação de projeto, numa WPS e no seu formulário impresso.

- **Duas formas de editar.** Arraste as pegas no desenho, ou passe para o separador **Valores** e escreva os números. Escolha a parte que quer editar (o chanfro, uma chapa, o suporte) numa lista ou clicando nela.
- **Passes tal como os solda.** Raiz, enchimento e acabamento definidos passe a passe, e soldaduras pelos dois lados (exterior e interior, em tubo), cada uma com os seus passes.
- **Só é cotado o que introduziu.** Uma cota que não deu não aparece, por isso o desenho nunca mostra um número que não escolheu.
- **Milímetros ou polegadas**, desenho a desenho.

<figure class="app-figure app-figure-wide update-figure">
    <button type="button" class="app-figure-frame app-figure-zoom" data-zoomable aria-label="Ampliar: o editor de juntas">
        <img src="/static/updates/pt/atlas-1-3-joint-editor.webp" width="1400" height="770" loading="lazy" decoding="async" alt="O editor da junta J-07, uma junta topo a topo em tubo com 9 mm de espessura e 114,3 mm de diâmetro exterior na posição H-L045: separadores Pegas e Valores, partes a escolher (Montagem, Peça A, Peça B, Chanfro) e o desenho com um chanfro de 60°, uma folga de 2 mm e três passes numerados, 141 na raiz e 135 nos passes 2 e 3">
    </button>
    <figcaption>Arraste as pegas ou escreva os valores: o desenho acompanha, passe a passe.</figcaption>
</figure>

**Na WPS.** Uma WPS escrita no Atlas leva o desenho da sua junta, feito a partir dos seus próprios valores, e **Imprimir formulário** imprime-o no quadro do esboço. Os desenhos que reutiliza ficam em **Biblioteca → Juntas**, que mostra as WPS em que cada um foi usado.

**Uma WPS a partir de um desenho.** A **Nova WPS** pode agora começar pela junta: desenhe-a, ou escolha uma das suas, e o tipo de junta, a espessura, a posição, o suporte e os passes ficam preenchidos. É o caminho inverso de importar uma WPS.

## Editar uma WPS em conjunto {#em-conjunto}

Quando alguém está a editar uma WPS, a Biblioteca mostra-o, com o nome dessa pessoa, ou *Várias pessoas a editar* quando há mais do que uma. Abra-a e pode **Ver em direto**, acompanhando cada alteração à medida que é feita, incluindo um desenho a ser arrastado, ou **Juntar-se** e editar com elas.

Ninguém se sobrepõe a ninguém sem saber. Se alguém guardar enquanto está a editar, o Atlas diz-lhe quem foi, e decide: substituir a versão dessa pessoa, ou continuar a editar a partir dela. As alterações por guardar que alguém deixou ficam à espera de que essa pessoa as retome ou descarte.

## Um código QR no cartão do soldador {#qr}

O cartão do soldador impresso passa a ter um código QR. Um cartão só é verdade no dia em que foi impresso; o código mostra o que é verdade hoje. Leia-o com qualquer telemóvel e abre-se uma página simples, só de leitura, com exatamente o que o cartão mostra (nome, número de trabalhador, empresa, cada qualificação com a sua norma, referência do certificado, gama e datas) e o estado de cada uma neste momento. Mais nada: nem outras pessoas, nem ficheiros, nem forma de entrar no Atlas.

- **Quem a pode abrir é decisão sua**, em **Definições → Quadro de qualificações → Código QR no cartão**: uma página de estado pública (a predefinição, para um encarregado ou o inspetor de um cliente com o cartão na mão), requer sessão (o código abre a pessoa no Atlas, só para os seus utilizadores), ou desligado (não é impresso nenhum código).
- **Um cartão perdido?** **Novo código QR**, na página da pessoa, substitui o código dela, e todos os cartões impressos antes deixam de abrir.
- A página da pessoa, o quadro de qualificações e a página por trás do código cabem no ecrã de um telemóvel, por isso a pergunta "quem está qualificado para esta WPS?" pode ter resposta junto à peça.

<figure class="app-figure app-figure-wide update-figure">
    <button type="button" class="app-figure-frame app-figure-zoom" data-zoomable aria-label="Ampliar: o cartão do soldador e o seu código QR">
        <img src="/static/updates/pt/atlas-1-3-pass-qr.webp" width="1600" height="768" loading="lazy" decoding="async" alt="O cartão do soldador impresso de André Cunha, A3001, com duas qualificações ISO 9606-1 (135 e 141) e um código QR; ao lado, a página que o código abre no telemóvel: as mesmas qualificações, cada uma marcada como válida, com o estado de hoje">
    </button>
    <figcaption>O cartão impresso e a página que o código QR abre no telemóvel: as mesmas qualificações, com o estado de hoje.</figcaption>
</figure>

## Operadores de soldadura e pessoal de END {#operadores}

As qualificações deixam de ser só para soldadores. Um registo pode agora estar **qualificado como** soldador, **operador de soldadura** (ISO 14732, ASME IX QW-361) ou **pessoal END** (ISO 9712, ASNT SNT-TC-1A, ANSI/ASNT CP-189, com método, nível e setor). Ficam no mesmo quadro, com os mesmos lembretes de caducidade e de confirmação, e a ronda de confirmação conhece o intervalo de cada um: seis meses para soldadores e operadores, uma verificação anual para END.

O Atlas também separa soldadores e operadores onde isso importa: o certificado de um soldador conta para soldadura manual e parcialmente mecanizada, o de um operador para soldadura totalmente mecanizada e automática. As juntas da Verificação de projeto têm um **Tipo de processo** para isso, tal como uma WPS.

## Quem pode soldar: mais perto da norma

A verificação dos soldadores contra uma WPS ou uma junta segue agora a ISO 9606 mais de perto:

- **Processos que se cobrem uns aos outros** na ISO 9606-1: o 135 e o 138 cobrem-se um ao outro, tal como o 121 e o 125, e o 141, o 143 ou o 145 cobrem o 141, o 142, o 143 e o 145 (o 142 só se cobre a si próprio). O resultado diz através de que qualificação um processo está coberto.
- **Chapa e tubo.** Um ensaio em chapa cobre tubo de grande diâmetro e tubo em rotação, e um ensaio em tubo cobre chapa, onde a norma o permite.
- **Espessura depositada, por processo.** As soldaduras de topo são avaliadas pelo que cada processo deposita, tal como a ISO 9606-1 as define. As linhas de um mesmo processo somam-se; quando o depósito de todos os outros processos está introduzido, o que falta é calculado. Nada é assumido onde isso pudesse esconder uma falha: numa junta de duas espessuras, ou de vários processos sem nada introduzido, o Atlas pergunta em vez de adivinhar.
- **As soldaduras de ângulo** são avaliadas pela espessura do material, não por um depósito nem por uma gama de diâmetros.
- **O grupo do material de base** é uma nota discreta, não um limite (a qualificação é definida pelo material de adição), exceto na soldadura sem material de adição.
- **O alumínio (ISO 9606-2)** tem as suas próprias regras, e os grupos de materiais de alumínio, cobre, níquel, titânio e zircónio passam a ser lidos e comparados.
- **Certificados que se contradizem**, como só chapa mas com uma gama de diâmetros de tubo, aparecem como Verificar, com o que há a corrigir, em vez de um vermelho sem explicação.

## Alterações mais pequenas

- **Formulário de WPS na sua língua.** O formulário de WPS do próprio Atlas imprime em português, inglês ou espanhol, com uma segunda língua opcional em letra pequena por baixo de cada etiqueta, para um cliente ou inspetor estrangeiro. Os valores ficam tal como foram escritos. Defina-o em **Definições → Formulário de WPS**.
- **Sequência de soldadura na importação.** Nas soldaduras pelos dois lados, a sequência de soldadura é lida do campo do formulário, de uma linha de sequência junto ao esboço, ou da numeração dos passes. Quando estas fontes não coincidem, fica assinalada para revisão em vez de se escolher uma.
- **O texto dos quadros de esboço** de uma WPS importada passa a servir de chave de pesquisa na Biblioteca.
- **Introdução de gamas de WPQR mais rápida.** Os WPQR sem gama de qualificação ficam reunidos numa só fila: **Introduzir gamas**, e depois **Guardar e seguinte** até ao fim. **Copiar gama de** um WPQR semelhante marca cada campo copiado até o confirmar contra este certificado, e as verificações que dependem de um campo por confirmar dizem-no.
- **Casas decimais mantidas tal como escritas** nas gamas dos WPQR, nas gamas dos certificados de soldador, nos limites de entrega térmica e na calculadora de entrega térmica. 9,50 continua 9,50.
- Tudo o que é novo está em português, inglês e espanhol.

## Bom saber

- **A Verificação de projeto vale o que vale a sua biblioteca.** Compara com as gamas dos WPQR e as qualificações de soldadores tal como foram introduzidas no Atlas. Um WPQR sem gama não é verificado, e a junta di-lo; a fila em **Introduzir gamas** é a forma mais rápida de as preencher.
- **O Atlas verifica, a decisão é sua.** A Verificação de projeto e o mapa de cobertura comparam o que introduziu; não deduzem gamas a partir das normas nem certificam conformidade. Os WPQR e os certificados continuam a ser a referência, e a decisão continua com a pessoa responsável.
- **O desenho é uma imagem do que introduziu.** O chanfro, a folga e as soldaduras que desenha não são verificados contra nada.
- **A página pública do cartão mostra o que o papel mostra.** Se preferir que ninguém fora da sua empresa a possa abrir, mude o código QR para requer sessão ou desligado antes de imprimir os cartões.
- **°F no editor de gamas de WPQR** ainda não é lido: uma temperatura escrita em °F é assinalada, nunca adivinhada. Por agora, introduza-a em °C.

## O que vem a seguir

Vamos continuar a fazer o que fizemos aqui: encontrar onde o Atlas ainda lhe custa tempo e tirar-lho. Se alguma coisa no Atlas lhe faz perder tempo, [diga-nos](/pt/atlas-free-trial.html); vai diretamente para a lista.

O Atlas 1.3 já está disponível para todos os clientes do Atlas, sem custo adicional.

A equipa Delteris
