## **Sobre a Ferramenta**
FrameWeb Editor é uma ferramenta CASE(Computer-Aided Software Engineering) para o método FrameWeb, que provê uma interface gráfica para a construção dos principais modelos especificados pela linguagem, além de prover verificações à nível de modelo e outras funcionalidades comumente utilizadas em ferramentas de modelagem.

## **Instruções de Instalação**
A ferramenta foi construída utilizando-se o plugin Sirius, da Plataforma Eclipse, portanto para utilização e edição da própria ferramenta, é necessário configurar o ambiente eclipse, instalando os componentes necessários.

**Preparação do Ambiente**
- O primeiro passo é instalar o Eclipse Modeling Tools, um package do Eclipse próprio para modelagem.
http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/keplersr2

- Com o Eclipse Modeling Tools instalado e inicado acesse: Help>"Install Modeling Components" e selecione o plugin Sirius, localizado na seção "Concrete Syntax Development".

**Instalação dos meta-modelos e da ferramenta**
- Após os passos anteriores, é hora de instalar os meta-modelos da linguagem FrameWeb, fazendo o download dos arquivos deste repositório, e importando no eclipse através da opção Import > "Existing Projects into Workspace", deverão ser importadas as seguintes pastas:
   - br.ufes.inf.nemo.FrameWeb_Martins2015.edit
   - br.ufes.inf.nemo.FrameWeb_Martins2015.editor
   - br.ufes.inf.nemo.FrameWeb_Martins2015.model

- Para a instalação e utilização da ferramenta tendo como base estes meta-modelos, clique com o botão direito no projeto br.ufes.inf.nemo.FrameWeb_Martins2015.editor e selecione "Run As">"Eclipse Application"

- Neste ambiente, repita o passo Import > "Existing Projects into Workspace" e importe agora a pasta br.ufes.inf.nemo.FrameWeb_Martins2015.design e o ambiente já estará pronto para a criação dos modelos FrameWeb

- Para criar um novo arquivo FrameWeb clique com o botão direito do Mouse no Project Explorer, selecione New>Modeling Project e no projeto selecione New>Other>"FrameWeb Model" e escolha a opção "Project" no campo "Model Object" para a criação de um novo modelo FrameWeb

- Para utilizar o editor gráfico e começar a desenvolver o modelo, clique com o botão direito no Projeto e em "ViewPoints Selection" selecione o FrameWebViewpoint, assim, ao clicar com o botão direito no Projeto FrameWeb que criou no passo anterior poderá selecionar a opção "New Representation", que irá criar uma representação gráfica para aquele modelo. Agora basta utilizar os componentes no painel direito para a criação dos novos elementos e o painel de propriedades na parte inferior para edição de suas respectivas propriedades.

