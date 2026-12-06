# Python integrado ao Vim

O Vim pode ser compilado com suporte à interface Python 3. Isso é diferente de editar arquivos `.py` ou executar `python3` externamente.

Verifique com `vim --version` e, dentro do Vim, `:echo has('python3')`.

Para executar externamente o arquivo atual: `:!python3 %`. Esse comando não exige que o Vim tenha suporte incorporado a Python.

Consulte `:help python3` na instalação.