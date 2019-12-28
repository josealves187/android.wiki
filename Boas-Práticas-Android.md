

<div class="repository-content ">
  <div id="wiki-content" class="d-flex flex-column flex-md-row">
    <div id="wiki-body" class="mt-4 flex-auto min-width-0 gollum-markdown-content">
        <div class="markdown-body">
          <p>Esta página tem por objetivo reunir as boas práticas para o desenvolvimento <em><strong>Android</strong></em>, para garantir uma melhor legibilidade do código. De maneira geral, um código legível é objetivo, simples e de fácil compreensão, não possui duplicidades, é eficiente e faz apenas o que é proposto. Para auxiliar na busca por este resultado, a seguir serão descritas boas práticas que visam a criação de um código fonte de qualidade. Ele é utilizado pela equipe de desenvolvimento da <a href="https://crosoften.com/" rel="nofollow">Crosoften Tecnologia e Inovação</a> com o propositório de padronizar e manter uma melhor qualidade de código.</p>
<p>Grande parte deste material é baseado nos padrões da plataforma Android, descritos no <a href="https://source.android.com/setup/code-style" rel="nofollow">Android Open Source Project Code Style</a></p>
<h3>
<a id="user-content-idioma-de-desenvolvimento" class="anchor" href="#idioma-de-desenvolvimento" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Idioma de desenvolvimento</h3>
<hr>
<p>Todo o código deverá ser desenvolvido em Inglês, salvo o uso de bibliotecas escritas em outro idioma e os comentários utilizados durante a aplicação.</p>
<h3>
<a id="user-content-indentação-do-código" class="anchor" href="#indenta%C3%A7%C3%A3o-do-c%C3%B3digo" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Indentação do Código</h3>
<hr>
<p>O tamanho da indentação será o valor <em>default</em> configurado no Android Studio (4 espaços).
Ainda em relação à indentação, é importante que todo o código alinhado esteja indentado, assim como as quebras de linhas longas.
Em relação ao comprimento das linhas, fica definido o comprimento de demarcação do Android Studio (100 caracteres).</p>
<h3>
<a id="user-content-nomes-das-classes-variáveis-e-constantes" class="anchor" href="#nomes-das-classes-vari%C3%A1veis-e-constantes" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Nomes das Classes, Variáveis e Constantes</h3>
<hr>
<p>Criar nomes expressivos, que digam exatamente o que o elemento faz ou porque ele existe no idioma Inglês.</p>
<h3>
<a id="user-content-convenção-de-nomeação-de-campos" class="anchor" href="#conven%C3%A7%C3%A3o-de-nomea%C3%A7%C3%A3o-de-campos" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Convenção de nomeação de Campos</h3>
<hr>
<p>Os nomes de campos não públicos e não estáticos começam com <strong>m</strong>:</p>
<pre><code>private int mPrivate;
</code></pre>
<p>Os nomes dos campos estáticos começam com <strong>s</strong>:</p>
<pre><code>private static MyClass sSingleton;
</code></pre>
<p>Os campos finais públicos estáticos  (constantes) são escritos com todas as letras maiúsculas, com palavras separadas com <em>underlines</em></p>
<pre><code>public static final int SHARED_IS_LOGGED = "SHARED_IS_LOGGED";
</code></pre>
<p>Outros campos começam com uma letra minúscula seguido de CamelCase:</p>
<pre><code> public int useCase;
</code></pre>
<h3>
<a id="user-content-comentários-e-documentação" class="anchor" href="#coment%C3%A1rios-e-documenta%C3%A7%C3%A3o" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Comentários e Documentação</h3>
<hr>
<p>Toda classe e método público não trivial que você escreve deve conter um comentário Javadoc com pelo menos uma frase descrevendo o que a classe ou o método faz. Esta frase deve começar com um verbo descritivo de terceira pessoa.</p>
<pre><code>   /**
     * Realiza o backup de uma base de dados local. Obtém os dados do dispositivo e
     * faz a cópia em seu cartão de memória.
     * @param context
     * @throws IOException
     */
    public static final void backupBancoDados(Context context) throws IOException {

        File origem = new File("/data/data/" + context.getPackageName() + "/databases/", "backUP.db");
        File destino = new File(Environment.getExternalStorageDirectory(), FILE);
        org.apache.commons.io.FileUtils.copyFile(from, to);
    }
</code></pre>
<p>Lembrando que o nome e o conteúdo de um método devem tornar o uso dos comentários desnecessário.</p>
<h3>
<a id="user-content-escrita-de-métodos" class="anchor" href="#escrita-de-m%C3%A9todos" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Escrita de Métodos</h3>
<hr>
<p>Sempre que  possível, procure escrever métodos pequenos e focados. O método não deve fazer mais do que ele se propõe a fazer. Se um método exceder 40 linhas ou mais, pense se ele pode ser quebrado em outro(s) métodos sem prejudicar a estrutura do programa.</p>
<h3>
<a id="user-content-declaração-de-variáveis" class="anchor" href="#declara%C3%A7%C3%A3o-de-vari%C3%A1veis" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Declaração de Variáveis</h3>
<hr>
<p>Declare as variáveis na parte superior do arquivo ou imediatamente antes do método que a utiliza.</p>
<p>As variáveis &#8203;&#8203;locais devem ser declaradas no ponto em que são usadas pela primeira vez. Todas as declarações de variável local devem conter um inicializador.</p>
<p>As variáveis &#8203;&#8203;de <em>loop</em> devem ser declaradas na declaração <em>for</em>, a menos que haja um bom motivo para fazer o contrário:</p>
<pre><code>for (int i = 0; i &lt; n; i++) {
    facaAlgo(i);
}

for (Iterator i = c.iterator(); i.hasNext(); ) {
    facaAlgo(i.next());
}
</code></pre>
<h3>
<a id="user-content-utilização-de-chaves" class="anchor" href="#utiliza%C3%A7%C3%A3o-de-chaves" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Utilização de Chaves</h3>
<hr>
<p>Procure sempre utilizar chaves para indicar blocos de código.</p>
<pre><code>class MinhaClasse {
    int funcao() {
        if (algo) {
            // faz algo...
        } else {
            // faz outra coisa...
        }
    }
}
</code></pre>
<p>Caso a estrutura condicional (condição e corpo) caibam em uma mesma linha, você pode (mas não é obrigado a faze-lo) colocar tudo em uma linha.
Estes códigos serão aceitáveis:</p>
<pre><code>if(condicao){
    corpo();
}

if(condicao) corpo();
</code></pre>
<p>Mas esse tipo de código é uma má prática:</p>
<pre><code>if(condicao)
    corpo();
</code></pre>
<h3>
<a id="user-content-utilização-de-anotações" class="anchor" href="#utiliza%C3%A7%C3%A3o-de-anota%C3%A7%C3%B5es" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Utilização de Anotações</h3>
<hr>
<p>Quando as anotações são aplicadas a uma classe, método ou construtor, eles são listados após o bloco de documentação e devem aparecer como uma anotação por linha</p>
<pre><code>/**Este é o bloco de documentação da classe */
@AnotacaoA
@AnotacaoB
public class MinhaClasse { }
</code></pre>
<p>As anotações que se aplicam as variáveis/atributos devem estar listadas na mesma linha e imediatamente antes da declaração da variável, a menos que a linha atinja o comprimento máximo.</p>
<pre><code>@Nullable @Mock 
DataManager dataManager; 
</code></pre>
<h3>
<a id="user-content-nomeação-de-pacotes" class="anchor" href="#nomea%C3%A7%C3%A3o-de-pacotes" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Nomeação de Pacotes</h3>
<hr>
<p>O nome do pacote principal deve ser nomeado como o seguinte padrão:
<code>com.&lt;nome da empresa ou entidade&gt;.&lt;nome do projeto&gt;</code> e.g. br.com.crosoften.project</p>
<table>
<thead>
<tr>
<th>Nome do Pacote</th>
<th>Descrição</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>commom</code></td>
<td>Contém todas as classes  a classes comums ao projeto, classes de domínio geral.</td>
</tr>
<tr>
<td><code>data</code></td>
<td>Contém todo o material relacionado ao banco de dados (dao, database e entities)</td>
</tr>
<tr>
<td><code>di</code></td>
<td>Contém todo o material relacionado a Injeção de Dependências. (base, component, module)</td>
</tr>
<tr>
<td><code>network</code></td>
<td>Contém todas os adapters ou configurações de rede</td>
</tr>
<tr>
<td><code>utils</code></td>
<td>Contém todas as classes que não pertencem a nenhum grupo anterior, classes váriadas	podem ser guardadas no pacote útils</td>
</tr>
<tr>
<td><code>services</code></td>
<td>Contém todas as interfaces não relacionadas a rede</td>
</tr>
<tr>
<td><code>view</code></td>
<td>Contém tudo relacionado a View do aplicativo.(activities, fragments, adapters, animations, customs, dialogs, fragments e notifications)</td>
</tr>
<tr>
<td><code>viewmodel</code></td>
<td>Contém as classes de ViewModel, onde é realizada a regra de negócio a ser apresentada nas views</td>
</tr>
</tbody>
</table>
<h3>
<a id="user-content-nomeação-de-classes" class="anchor" href="#nomea%C3%A7%C3%A3o-de-classes" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Nomeação de Classes</h3>
<hr>
<p>Nomes de Classes são escritas no padrão <a href="https://pt.wikipedia.org/wiki/CamelCase" rel="nofollow">CamelCase</a>
Para classes que estendem um componente Android, o nome da classe deve terminar com o nome do componente; por exemplo: <code>SignInActivity</code>, <code>SignInFragment</code>, <code>ImageUploaderService</code>, <code>ChangePasswordDialog</code>.</p>
<h4>
<a id="user-content-arquivos-de-layout" class="anchor" href="#arquivos-de-layout" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Arquivos de Layout</h4>
<hr>
<p>Os arquivos de layout devem corresponder ao nome dos componentes do Android para os quais eles se destinam, iniciando o nome com o tipo do componente.
Por exemplo se criarmos um layout para a classe <code>LoginActivity</code>, o nome do arquivo de layout deve ser <code>activity_login.xml</code>.</p>
<table>
<thead>
<tr>
<th>Componente</th>
<th>Nome da Classe</th>
<th>Nome do Arquivo de Layout</th>
</tr>
</thead>
<tbody>
<tr>
<td>Activity</td>
<td><code>ProfileUserActivity</code></td>
<td><code>activity_profile_user.xml</code></td>
</tr>
<tr>
<td>Fragment</td>
<td><code>LoginFragment</code></td>
<td><code>fragment_login.xml</code></td>
</tr>
<tr>
<td>Dialog</td>
<td><code>ChangePasswordDialog</code></td>
<td><code>dialog_change_password.xml</code></td>
</tr>
<tr>
<td>AdapterView item</td>
<td>---</td>
<td><code>item_pessoa.xml</code></td>
</tr>
<tr>
<td>Content layout</td>
<td>---</td>
<td><code>content_status.xml</code></td>
</tr>
</tbody>
</table>
<p>Um caso ligeiramente diferente é quando criamos um layout que será inflado por um <code>Adapter</code>, por exemplo, para preencher um <code>ListView</code>. Nesse caso, o nome do layout deve começar com <code>item_</code>.</p>
<p>Veja que existem casos em que essas regras não serão possíveis de aplicar. Por exemplo, ao criar arquivos de layout que se destinam a fazer parte de outros layouts. Neste caso, você deve usar o prefixo <code>content_</code>.</p>
<h3>
<a id="user-content-arquivos-de-definição-de-valores" class="anchor" href="#arquivos-de-defini%C3%A7%C3%A3o-de-valores" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Arquivos de Definição de Valores</h3>
<p>Arquivos de recursos na pasta <code>res\values</code> são definidos no <strong>plural</strong>
por exemplo:
<code>strings.xml</code> - Strings Localizáveis
<code>styles.xml</code> - Contém todos os temas, Estilos de Layout
<code>colors.xml</code> - Lista de Cores
<code>dimens.xml</code> - Dimensões utilizadas nos layouts
<code>config.xml</code> - Guarda informações para configurar o projeto (urls, chaves de APIS)</p>
<h3>
<a id="user-content-fechamento-de-tags" class="anchor" href="#fechamento-de-tags" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Fechamento de TAGs</h3>
<p>Quando um elemento XML não tem nenhum conteúdo, você deve usar tags de auto-fechamento</p>
<p>Esta é uma <strong>boa prática</strong>:</p>
<div class="highlight highlight-text-xml"><pre>&lt;<span class="pl-ent">TextView</span>
	android:id=<span class="pl-s"><span class="pl-pds">"</span>@+id/text_view_profile<span class="pl-pds">"</span></span>
	android:layout_width=<span class="pl-s"><span class="pl-pds">"</span>wrap_content<span class="pl-pds">"</span></span>
	android:layout_height=<span class="pl-s"><span class="pl-pds">"</span>wrap_content<span class="pl-pds">"</span></span> /&gt;</pre></div>
<p>Esta é uma <strong>má prática</strong> :</p>
<div class="highlight highlight-text-xml"><pre><span class="pl-c"><span class="pl-c">&lt;!--</span> Não faça isso! <span class="pl-c">--&gt;</span></span>
&lt;<span class="pl-ent">TextView</span>
    <span class="pl-e">android</span><span class="pl-e">:</span><span class="pl-e">id</span>=<span class="pl-s"><span class="pl-pds">"</span>@+id/text_view_profile<span class="pl-pds">"</span></span>
    <span class="pl-e">android</span><span class="pl-e">:</span><span class="pl-e">layout_width</span>=<span class="pl-s"><span class="pl-pds">"</span>wrap_content<span class="pl-pds">"</span></span>
    <span class="pl-e">android</span><span class="pl-e">:</span><span class="pl-e">layout_height</span>=<span class="pl-s"><span class="pl-pds">"</span>wrap_content<span class="pl-pds">"</span></span> &gt;
&lt;/<span class="pl-ent">TextView</span>&gt;</pre></div>
<h3>
<a id="user-content-nomeando-identificadores-no-layout-xml---declaração-de-variáveis-de-elementos-de-exibição" class="anchor" href="#nomeando-identificadores-no-layout-xml---declara%C3%A7%C3%A3o-de-vari%C3%A1veis-de-elementos-de-exibi%C3%A7%C3%A3o" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Nomeando identificadores no Layout XML /  Declaração de Variáveis de Elementos de Exibição</h3>
<hr>
<p>Quando for criar identificadores nos arquivos de layout ou declarar variáveis do tipo de elementos de exibição, sempre tome o acrônimo do elemento como prefixo do identificador ou do nome da variável, por exemplo, TextView = tv_. Caso ele seja de nome único, replicá-lo, por exemplo, Switch = switch_</p>
<table>
<thead>
<tr>
<th>Elemento</th>
<th>Acrônimo</th>
<th>Exemplo</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>TextView</code></td>
<td><code>tv</code></td>
<td><code>tv_text</code></td>
</tr>
<tr>
<td><code>ImageView</code></td>
<td><code>iv</code></td>
<td><code>iv_image</code></td>
</tr>
<tr>
<td><code>Button</code></td>
<td><code>btn</code></td>
<td><code>btn_enviar</code></td>
</tr>
<tr>
<td><code>RadioButton</code></td>
<td><code>rb</code></td>
<td><code>rb_select</code></td>
</tr>
<tr>
<td><code>EditText</code></td>
<td><code>et</code></td>
<td><code>et_words</code></td>
</tr>
<tr>
<td><code>Spinner</code></td>
<td><code>spinner</code></td>
<td><code>spinner_select</code></td>
</tr>
<tr>
<td><code>ListView</code></td>
<td><code>lv</code></td>
<td><code>lv_list</code></td>
</tr>
</tbody>
</table>
<h3>
<a id="user-content-stringsxml" class="anchor" href="#stringsxml" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>strings.xml</h3>
<hr>
<p>Os nomes das strings começam com um prefixo que identifica a seção a que pertencem.</p>
<table>
<thead>
<tr>
<th>Prefixo</th>
<th>Descrição</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>app_</code></td>
<td>Uma mensagem ou texto geral do app</td>
</tr>
<tr>
<td><code>error_</code></td>
<td>Uma mensagem de erro</td>
</tr>
<tr>
<td><code>success_</code></td>
<td>Uma mensagem de sucesso</td>
</tr>
<tr>
<td><code>caps_</code></td>
<td>Uma mensagem em CAPSLOCK</td>
</tr>
<tr>
<td><code>required_</code></td>
<td>Indica um requisito para um campo</td>
</tr>
<tr>
<td><code>info_</code></td>
<td>Uma mensagem de informação</td>
</tr>
<tr>
<td><code>title_</code></td>
<td>Um título</td>
</tr>
<tr>
<td><code>action_</code></td>
<td>Uma ação como "salvar" ou "Criar"</td>
</tr>
</tbody>
</table>