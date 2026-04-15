## CORREÇÃO DO NOME DO PET SHOP [Fix #1](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/1)
Ajuste no header para corrigir a escrita do nome.

- Antes: **PatasFelizes**  
- Agora: **Patas Felizes**

Código atualizado:
```html
<span class="text-2xl font-extrabold text-white drop-shadow"> Patas Felizes </span>
```


## CORREÇÃO DA PALAVRA PROFISSIONALISMO [Fix #2](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/2)

Ajuste na section para corrigir erro de escrita no texto.

**Antes:**  
proficionalismo 
 
**Agora:**  
profissionalismo  

**Código atualizado:**
```html
<p class="text-lg text-gray-500 mb-8 max-w-lg">
  No Patas Felizes, cuidamos do seu amigo peludo com amor e profissionalismo.
  Localizado no coração de Florianópolis, atendemos cães, gatos e pequenos animais.
</p>
```
## CORREÇÃO DA PALAVRA CÃES [Fix #3](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/3)

Ajuste na seção para corrigir erro de escrita no texto.

**Antes:**  
cãe  

**Agora:**  
cães  

**Código atualizado:**
```html
<p class="text-lg text-gray-500 mb-8 max-w-lg">
  No Patas Felizes, cuidamos do seu amigo peludo com amor e profissionalismo.
  Localizado no coração de Florianópolis, atendemos cães, gatos e pequenos animais.
</p>
```

## CORREÇÃO DA PALAVRA ADESTRADORES [Fix #4](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/4)

Ajuste na seção `id="sobre"` para corrigir erro de escrita no texto.

**Antes:**  
adestradore  

**Agora:**  
adestradores  

**Código atualizado:**
```html
<p class="text-gray-300 text-lg leading-relaxed">
  O Pet Shop Patas Felizes nasceu em 2010 com a missão de oferecer cuidado completo e humanizado
  para animais de estimação. Nossa equipe é formada por veterinários, tosadores e adestradores
  apaixonados pelo que fazem.
</p>
```
## IMPLEMENTAR LOGO [Fix #5](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/5)

A logo não estava aparecendo no site. Foi realizada a organização das pastas, criando a estrutura `assets/img` para armazenar as imagens e facilitar o acesso pelo sistema.

No header, foi adicionado o caminho correto para exibição da logo.

**Código atualizado:**
```html
<div class="flex items-center gap-3">
  <img src="assets/img/logo-pet.png" alt="Logo Patas Felizes" class="w-12 h-12 rounded-full" />
  <span class="text-2xl font-extrabold text-white drop-shadow">Patas Felizes</span>
</div>
```

## IMPLEMENTAR FOTO DA SEÇÃO PRINCIPAL [Fix #6](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/6)

A foto do banner foi adicionada para melhorar a aparência visual do site.

Foi implementada na seção principal, criando um espaço responsivo que se adapta a diferentes tamanhos de tela e utilizando a imagem armazenada na pasta `assets/img`.

**Código atualizado:**
```html
<section class="bg-yellow-50 py-20 px-4">
  <div class="max-w-7xl mx-auto flex flex-col md:flex-row items-center gap-12">
    <div class="flex-1 text-center md:text-left">
      <div class="banner">
        <img src="assets/img/BANNER.png" alt="banner da empresa" class="w-full h-auto rounded-xl">
      </div>
      <a href="#contato"
        class="bg-yellow-350 text-black font-bold py-3 px-8 rounded-full text-lg hover:bg-yellow-400 transition">
        Agende sua Visita
      </a>
    </div>
  </div>
</section>
```
## IMPLEMENTAR FOTO DE CLIENTES [Fix #7](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/7)

As fotos dos clientes foram adicionadas à seção de depoimentos para enriquecer a experiência visual do site e aumentar a credibilidade do Pet Shop.

Cada cliente é representado por um card contendo imagem, comentário e nome.

Para adicionar novos clientes, basta duplicar o bloco de código abaixo, inserir a nova imagem na pasta `assets/img` e atualizar o caminho (`src`), nome e depoimento conforme necessário.

**Código utilizado:**
```html
<div class="bg-yellow-50 rounded-2xl p-6 shadow">
  <img src="assets/img/cliente1.avif" alt="Foto de Ana Lima" class="w-14 h-14 rounded-full mb-4 object-cover" />
  <p class="text-gray-700 italic mb-4">
    "Melhor pet shop da cidade! Minha cachorra adora vir aqui."
  </p>
  <span class="font-bold text-yellow-600">Ana Lima</span>
</div> 
```
## BOTÃO AGENDAMENTO DE VISITA [Fix #8](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/8)

O botão de agendamento apresentava baixa legibilidade, pois utilizava fundo amarelo claro com texto também em tom claro, dificultando a leitura.

Para resolver o problema, foi ajustada a combinação de cores, tornando o texto mais contrastante e visível.

**Alteração realizada na classe:**

- Antes:
`bg-yellow-300 text-yellow-100 font-bold py-3 px-8 rounded-full text-lg hover:bg-yellow-400 transition`

- Agora:
`bg-yellow-350 text-black font-bold py-3 px-8 rounded-full text-lg hover:bg-yellow-400 transition`

**Explicação das mudanças:**

- `bg-yellow-350`: tom de amarelo um pouco mais intenso que o `yellow-300`, aumentando levemente a saturação do fundo  
- `text-black`: substitui o amarelo claro por preto, criando alto contraste e melhorando a legibilidade  
- `hover:bg-yellow-400`: ao passar o mouse, o botão fica ainda mais escuro, destacando a interação  
- `font-bold`, `py-3 px-8`, `rounded-full`, `text-lg`: mantêm o estilo visual (negrito, espaçamento, bordas arredondadas e tamanho do texto)

**Resultado:**
- Melhor contraste entre fundo e texto  
- Maior acessibilidade e leitura facilitada  
- Aparência mais profissional e destacada

**Código atualizado:**
```html
<section class="bg-yellow-50 py-20 px-4">
  <div class="max-w-7xl mx-auto flex flex-col md:flex-row items-center gap-12">
    <div class="flex-1 text-center md:text-left">
      <div class="banner">
        <img src="assets/img/BANNER.png" alt="banner da empresa" class="w-full h-auto rounded-xl">
      </div>
      <a href="#contato"
        class="bg-yellow-350 text-black font-bold py-3 px-8 rounded-full text-lg hover:bg-yellow-400 transition">
        Agende sua Visita
      </a>
    </div>
  </div>
</section>
```
## MUDAR COR DO TEXTO DA SEÇÃO [Fix #9](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/9)

O texto da seção "Quem Somos" estava com baixa legibilidade, pois utilizava a cor `text-gray-300`, que é muito clara sobre fundo branco.

Para melhorar a leitura, a cor foi ajustada para um tom mais escuro.

**Alteração realizada:**

- Antes:
`text-gray-300`

- Agora:
`text-gray-700`

**Explicação da mudança:**

- `text-gray-300`: cinza claro, com pouco contraste em fundo branco  
- `text-gray-700`: cinza mais escuro, aumentando o contraste e facilitando a leitura  
- A alteração melhora a acessibilidade e deixa o conteúdo mais confortável para o usuário  

**Resultado:**
- Melhor legibilidade  
- Maior contraste entre texto e fundo  
- Aparência mais profissional  

**Código atualizado:**
```html
<section id="sobre" class="py-20 px-4 bg-white">
  <div class="max-w-4xl mx-auto text-center">
    <h2 class="text-3xl font-extrabold text-yellow-500 mb-6">Quem Somos</h2>
    <p class="text-gray-700 text-lg leading-relaxed">
      O Pet Shop Patas Felizes nasceu em 2010 com a missão de oferecer cuidado completo e humanizado
      para animais de estimação. Nossa equipe é formada por veterinários, tosadores e adestradores
      apaixonados pelo que fazem.
    </p>
    <p class="text-gray-700 text-lg leading-relaxed mt-4 text-black">
      Acreditamos que cada pet tem uma personalidade única, e por isso oferecemos atendimento
      personalizado para cada bichinho. Venha nos visitar! Estamos abertos de segunda a sábado,
      das 9h às 19h.
    </p>
  </div>
</section>
```
## CORREÇÃO DE HORÁRIO [Fix #10](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/10)

Foi identificado um conflito de informações no site, onde em um trecho constava o horário "das 8h às 18h" e em outro "das 9h às 19h".

O horário correto de funcionamento é **das 9h às 19h**, e a informação foi padronizada para evitar confusão aos clientes.

**Problema identificado:**
- Informações divergentes de horário no site  
- Possibilidade de clientes aguardarem atendimento fora do horário correto  

**Correção realizada:**
- Padronização do horário para **9h às 19h** em todos os trechos  

**Código atualizado:**
```html
<section id="sobre" class="py-20 px-4 bg-white">
  <div class="max-w-4xl mx-auto text-center">
    <h2 class="text-3xl font-extrabold text-yellow-500 mb-6">Quem Somos</h2>
    <p class="text-gray-700 text-lg leading-relaxed">
      O Pet Shop Patas Felizes nasceu em 2010 com a missão de oferecer cuidado completo e humanizado
      para animais de estimação. Nossa equipe é formada por veterinários, tosadores e adestradores
      apaixonados pelo que fazem.
    </p>
    <p class="text-gray-700 text-lg leading-relaxed mt-4 text-black">
      Acreditamos que cada pet tem uma personalidade única, e por isso oferecemos atendimento
      personalizado para cada bichinho. Venha nos visitar! Estamos abertos de segunda a sábado,
      das 9h às 19h.
    </p>
  </div>
</section>
```
## CORREÇÃO DE DOMÍNIO DO E-MAIL [Fix #10](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/10)

O endereço de e-mail exibido no site estava com o domínio incorreto.

**Antes:**  
`.com.rb`  

**Agora:**  
`.com.br`
  
```html
<p>contato@patasfelizes.com.br</p>
```
## CORREÇÃO DE NÚMERO DE TELEFONE [Fix #11](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/11)

O número de telefone exibido no site estava incorreto, utilizando um valor genérico "(48) 0000-0000", o que pode dificultar o contato dos clientes com o estabelecimento.

Para garantir que os usuários consigam entrar em contato corretamente, o número foi atualizado para o telefone real.

**Antes:**
```html
<p>(48) 0000-0000</p>
```
```html
<p>(48) 3232-4545</p>
```

## CORREÇÃO DE DATA NO RODAPÉ [Fix #12](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/12)

O ano exibido no rodapé do site estava desatualizado, mostrando "© 2021", o que pode transmitir falta de manutenção do sistema.

O valor foi atualizado para o ano correto.

**Antes:**
```html
<footer class="bg-yellow-600 py-6 px-4 text-center">
  <p class="text-yellow-100 text-sm">© 2021 Patas Felizes Pet Shop. Todos os direitos reservados.</p>
</footer>
```

## CRIAR MENSAGEM DE ERRO OU SUCESSO [Fix #13](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/13)

Ao enviar o formulário, não havia nenhum retorno para o usuário, o que causava a impressão de que o sistema não estava funcionando.

Foi implementada validação no JavaScript e mensagens de feedback para informar se há erro ou se o envio foi realizado corretamente.

## Alterações realizadas

- Validação de campos obrigatórios  
- Validação de formato de e-mail  
- Exibição de mensagens de erro com `alert()`  
- Abertura do WhatsApp com os dados preenchidos  
- Limpeza do formulário após envio  

## Código adicionado/alterado (resumido)

```javascript
// Validação de campos obrigatórios
if (!nome || !email || !servico || !data || !hora) {
  alert('Preencha todos os campos!');
  return;
}

// Validação de e-mail
const emailValido = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
if (!emailValido.test(email)) {
  alert('Digite um e-mail válido!');
  return;
}

// Abertura do WhatsApp com mensagem
window.open(url, '_blank');

// Limpar formulário após envio
form.reset();

```

## IMPLEMENTAR GRADE DE SERVIÇOS [Fix #15](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/15)

Foi implementada uma grade de serviços na seção "Nossos Serviços", exibindo as principais opções oferecidas pelo Pet Shop.

## Serviços adicionados

- Banho e Tosa  
- Consulta Veterinária  
- Hotel para Pets  
- Adestramento  
- Loja de Produtos  
- Vacinação  

## Código (resumido)

```html
<div class="grid grid-cols-1 md:grid-cols-3 gap-8">

  <div class="bg-white p-6 rounded-2xl shadow">
    <h3>Banho e Tosa</h3>
  </div>

  <div class="bg-white p-6 rounded-2xl shadow">
    <h3>Consulta Veterinária</h3>
  </div>

  <!-- outros cards seguem o mesmo padrão -->

</div>
```

## MENU DE NAVEGAÇÃO [Fix #16](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/16)

Ao acessar o site em dispositivos móveis, o menu de navegação não se adaptava corretamente, fazendo com que os itens ficassem comprimidos ou saíssem da tela.

Foi realizado um ajuste no layout utilizando classes do Tailwind para tornar o menu mais responsivo.

## Alterações realizadas

- Adicionado `flex-wrap` para permitir quebra de linha no menu  
- Reduzido o espaçamento com `gap-4` para melhor encaixe em telas menores  
- Adicionado `justify-center` no mobile para centralizar os itens  
- Mantido `md:justify-end` para alinhar à direita em telas maiores  

## Antes
```html
<ul class="flex gap-6 text-white font-semibold text-sm">
```
## IMPLEMENTAR GALERIA DE PETS ATENDIDOS [Fix #17](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/17)

Foi criada uma galeria para exibir fotos de pets já atendidos pelo Pet Shop, tornando o site mais visual e aumentando a confiança dos clientes.

## Como foi implementado

- Criação de uma nova seção com `id="pets atendidos"`  
- Uso de layout em grade (`grid`) para organizar os cards  
- Cada pet é exibido em um card com imagem, nome e serviço realizado  
- Imagens carregadas da pasta `assets/img`  

## Código (resumido)

```html
<div class="grid grid-cols-1 md:grid-cols-3 gap-8">

  <div class="bg-yellow-50 p-6 rounded-2xl shadow">
    <img src="assets/img/pet1.jpg">
    <h3>Thor</h3>
    <p>Banho e tosa</p>
  </div>

  <!-- outros pets seguem o mesmo padrão -->

</div>
```

## SISTEMA DE AGENDAMENTO [Fix #18](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/18)

Foi implementado um sistema de agendamento online diretamente no site, permitindo que o cliente escolha o serviço, data e horário sem precisar entrar em contato manualmente.

## Como foi implementado

- Substituição do formulário simples de contato por um formulário de agendamento  
- Adição de novos campos:
  - Serviço (`select`)  
  - Data (`input type="date"`)  
  - Horário (`input type="time"`)  
- Manutenção dos campos de nome, e-mail e mensagem  
- Integração com o JavaScript para envio via WhatsApp  

## Código (resumido)

```html
<form id="formContato">

  <input type="text" id="nome">
  <input type="email" id="email">

  <select id="servico">
    <option>Banho e Tosa</option>
    <option>Consulta Veterinária</option>
  </select>

  <input type="date" id="data">
  <input type="time" id="hora">

  <button type="submit">Agendar</button>

</form>
```
## IMPLEMENTAR BOTÃO DE WHATSAPP NA TELA [Fix #19](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/19)

Foi adicionado um botão flutuante do WhatsApp para facilitar o contato direto com o cliente.

## Como funciona

- O botão é um link (`<a>`) que redireciona para o WhatsApp usando a URL `https://wa.me/`  
- A classe `fixed` mantém o botão fixo na tela, mesmo ao rolar a página  
- `bottom-5 right-5` posiciona o botão no canto inferior direito  
- `bg-green-500` define a cor verde padrão do WhatsApp  
- `hover:bg-green-600` escurece o botão ao passar o mouse  
- A imagem dentro do botão representa o ícone do WhatsApp  

## Importante

- O número deve estar no formato correto, sem espaços ou caracteres especiais  

**Exemplo correto:**
```html
https://wa.me/554832324545
```
## CORREÇÃO DO ATRIBUTO LANG [Fix #20](https://github.com/gabrieliarpini/uc-09-atualizacao-manutencao-software/issues/20)

O atributo `lang` da tag `<html>` estava incorreto, o que pode afetar acessibilidade, SEO e interpretação do idioma pelos navegadores.

## Alteração realizada

**Antes:**
```html
<html lang="pt">
```