A Wallace project needs a particular directory structure (it is based on the psiTurk directory structure, though slightly different). A Wallace directory has to have the following components:

* `config.txt` -- this is a configuration file that includes both psiTurk configuration options, and just a few Wallace-specific config options. Importantly, this is the name of your experiment class, for example:

```
[Experiment Configuration]
experiment = Bartlett1932

... more PsiTurk config options ...
```