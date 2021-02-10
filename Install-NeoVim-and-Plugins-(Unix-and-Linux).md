[[Home]] -> [[Developer Guide]] ->

**IN PROGRESS - NOT VERIFIED** 

## Ubuntu Linux (20.04.2 LTS) 

This setup works with OpenJDK. That is the main reason you might consider it instead of JetBrains IntelliJ IDEA, Eclipse IDE, NetBeans, or VSCode (They only work with the commercial Oracle JDK). NeoVim lacks support for Java refactoring, and there are some inconveniences related to running individual unit test cases (see "Before you proceed," below).

This setup follows general advice from [Christian Chiarulli](https://www.chrisatmachine.com/Neovim/02-vim-general-settings/) and Java-specific advice from [Zignar](https://zignar.net/2019/11/21/setup-neovim-for-java-development/).

### Before you proceed

Be aware:

* The test-vim plugin has a gradle test runner for Java, but it requires gradle to be on the path. A setup that uses the gradle wrapper to download gradle instead of installing gradle on the instance will not work. The plugin will not find ./gradlew. The Cobol Check project is set up that way. 
* When you install gradle directly on Ubuntu 20.04.2, it conflicts with the JDK 15 toolchain. So, you cannot use the convenience methods of test-vim to run tests from within NeoVim. 

In principle, you could extend the plugin or specify a custom test running, but that may require more of your time than you are willing to invest. 

While editing, you can enter the command 

```shell 
:!./gradlew ... 
``` 

but this does not provide the level of convenience you normally get with the test-vim plugin. 

You _can_ do this sort of thing

```shell
:!./run test --tests com.neopragma.cobolcheck.KeywordsTest.when_the_token_is_TRUE_it_is_treated_as_a_boolean_expected_result
``` 

but it will be a long, rainy day. 

### Installation

Install required and recommended packages.

```shell
sudo apt install \
     curl \
     xsel \
     python3-pip \
     neovim 
``` 

Make sure you have the latest pynvim.

```shell 
python3 -m pip install --user --upgrade pynvim
```

Create some files for configuration settings.

```shell 
cd 
mkdir -p .config/nvim
touch .config/nvim/init.vim
mkdir -p .config/nvim/general 
touch .config/nvim/general/settings.vim
touch .config/nvim/general/paths.vim
```


