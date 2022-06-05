# Neodigm 55 Declarative Attributes API | Roadmap v2.3

### Neodigm Popups (NeodigmSodaPop)

| Attribute | Options | JavaScript | Comment |
|-----------|---------|------------|---------|
| data-n55-claire-theme| string \| array \| inherit \| random | NeodigmClaire.setTheme( option ) | The ARRAY option will choose one of the provided themes at random, however the RANDOM option will display one from ALL available themes (except disabled) |
| data-n55-claire-waxoff | circles \| rectangles \| gears \| stars | NeodigmClaire.waxOn( DOM query, option ) | WaxOff will progressively OBSCURE the underlying content of one or more elements with a generative opaque animation |
| data-n55-claire-waxon | circles \| rectangles \| gears \| stars | NeodigmClaire.waxOn( DOM query, option ) | WaxOn will progressively EXPOSE the underlying content of one or more elements with a generative opaque animation |
| data-n55-sodapop-modal | true \| false | NA | A modal dialog popup cannot be closed until the neodigmSodaPop.close() function is called |
| data-n55-sodapop-size | small \| medium \| large | NA ||