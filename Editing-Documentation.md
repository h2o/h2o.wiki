
in order to compile the documentation you need two perl modules: `Text::MicroTemplate` and `HTML::TokeParser::Simple`

install them e.g. via:
```
PERL_CPANM_OPT="--mirror https://cpan.metacpan.org/" sudo cpanm --notest Text::MicroTemplate HTML::TokeParser::Simple
```

then go and edit documentation in the `srcdoc` folder. after you are finished you can compile them from your build directory via `make doc` and the compiled docs will be generated into the projects `doc` folder.