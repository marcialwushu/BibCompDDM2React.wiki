# Ambiente de desenvolvimento no React Native

Para testar nossas aplicações em dispositivos reais iremos utilizar **emuladores** que são apps que imitam o funcionamento de um dispositivo físico dentro do nosso sistema. Infelizmente no **Windows** e no **Linux** ainda não é possível configurar um emulador de **iOS** de forma nativa e, por isso, vamos focar no **Android** nessas duas plataformas.

## Editor

O editor de código que utilizo para construção das minhas apps mobile é o **Visual Studio Code** da Microsoft. Com ele tenho uma interface muito semelhante aos editores **Sublime Text** e **Atom** enquanto mantenho recursos como autocomplete, debugging e outras features presentes apenas em IDE's.

O VSCode **não é obrigatório** e você pode utilizar o que preferir. Dentre os que eu recomendo estão: VSCode, Sublime Text, Atom e Vim.

---

## Android

Para termos um ambiente de desenvolvimento para Android iremos instalar a SDK do mesmo com ferramentas adicionais para executarmos nossa app em um emulador. Da mesma forma, ao fim desse guia você também poderá emular sua aplicação em seu dispositivo físico utilizando USB.

O ambiente Android pode ser configurado no Mac OSX, Linux e Windows, siga o guia abaixo de acordo com seu sistema operacional.

## Windows

Para configurar o ambiente Android no Windows, vamos precisar instalar 4 dependências:
**Node, Python2, JDK e Android Studio**.

### Instalando chocolatey

Para instalar as libs no Windows, vamos utilizar um gerenciador de pacotes do Windows chamado Chocolatey. Essa ferramenta nos possibilita instalar dependências e ferramentas no sistema com poucos comandos e tudo pelo terminal.

Execute o prompt de comando ou powershell como administrador utilizando a tecla “Windows + X” ou clicando com o botão direito sobre o botão “Iniciar”:

![](https://res.cloudinary.com/marcialwushu/image/upload/v1541444416/FGF/ambiente-react-native-pdf01.jpg)

Agora, você deve executar os comandos abaixo de acordo com a opção que você clicou:

**Command Prompt**

Caso a opção que você tenha clicado tenha o nome de Command Prompt, execute o comando abaixo na janela aberta para instalar o Chocolatey:

```cmd
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -
InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object
System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"

```

**Powershell**

Caso a opção tenha sido **Powershell**, execute o comando abaixo para verificar se você possui permissões para instalar dependências com o terminal:

```
Get-ExecutionPolicy

```

Se o retorno desse comando for “**Restricted**”, execute o próximo comando em seu terminal, se não, prossiga para o **próximo passo**:

```
Set-ExecutionPolicy AllSigned

```

Agora, execute o seguinte comando para instalar o Chocolatey:

```
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object
System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

```

Agora, teste se a instalação ocorreu corretamente executando o seguinte comando no seu terminal (nada irá acontecer, mas não deve retornar erros). Nesse passo pode ser necessário reiniciar seu terminal.

```
choco

```

Agora vamos instalar o **Node, Python2 e a JDK8** (Java Development Kit 8).

```
choco install -y nodejs.install python2 jdk8

```




