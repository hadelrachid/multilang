# DomainMultiLang (`multilang`) 🌐

> Plugin oficial **Multi-Idioma (`PT / EN / ES`)** e **Multi-Moeda (`BRL / USD / EUR`)** para o **[Domain-System OS (CockPit)](https://github.com/hadelrachid/domain-system)**.

## Visão Geral
- **Arquitetura Ring 3 (SOLID):** zero acoplamento rígido com temas ou outros plugins; degradação graciosa para `pt-BR / BRL` quando desativado.
- **Detecção Automática Zero-Latência:** prioridade `Cookie/Sessão > CF-IPCountry > Accept-Language > pt-BR`.
- **Tradução em 2 Camadas:** dicionários locais instantâneos para interface + cache em banco (`multilang_content_translations`) para catálogo de produtos, cursos e páginas.
- **Multi-Moeda (`BRL ↔ USD ↔ EUR`):** conversão e formatação automática com cache local de cotações.
- **SEO Internacional:** emissão de `<html lang>` e tags `hreflang` integradas via hook com o plugin `seo`.

## Status
🚧 Em preparação conforme plano arquitetural oficial (`docs/PLANO_IMPLEMENTACAO_I18N_MULTIMOEDA.md`).

## Licença
Distribuído sob a licença **MIT**. Veja [LICENSE](LICENSE).
