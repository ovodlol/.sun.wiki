Oi esse é a pequena wiki do .sun <br>
para começar qual é o objetivo do .sun
<ul>
<li> Ajudar iniciantes no neovim
<li> Melhorar a experiência de novos usuários
<li> Manter uma lista simples
</ul>

<h2>Pré-requisitos</h2>
<ul>
<li> Neovim (versão 0.8 ou superior)
<li> Git (Instalação do repositório)
<li> Golang (instalação dos pacotes do LSP)
<ul>
<li> Gopls (opcional, transforma o neovim numa IDE de Golang)
<li> Golangci-lint (opcional, verificação de código Go)
</ul></ul>

<h2>Instalação</h2>
<ol>
<li>Clone o repositório:
<ul>
<li> No linux/mac coloque isso:
<pre><code>git clone https://github.com/ovodlol/.sun ~/.config/nvim
rm -rf ~/.config/nvim/.git
</code></pre>

<li> No windows coloque isso:
<pre><code>git clone https://github.com/ovodlol/.sun $env:LOCALAPPDATA\nvim
Remove-Item $env:LOCALAPPDATA\nvim\.git -Recurse -Force
</code></pre>
</ul>

<li>Abra o Neovim e o Lazy irá instalar automaticamente os plugins configurados no seu <code>laz.lua</code>:<br>
<ul>
<li>E espere terminar a instalação
<li>Se der erro reinicie o Neovim
</ul>

<li>Instale as dependências do LSP de Go (se estiver usando Go):
<ul>
<pre><code>go install golang.org/x/tools/gopls@latest
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
</pre></code>

</ul>
</ol>

<a href="https://github.com/ovodlol/.sun/wiki/Plugins">Plugins</a>