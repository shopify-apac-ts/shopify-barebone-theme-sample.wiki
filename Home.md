# [Layouts](https://shopify.dev/docs/themes/architecture/layouts)

## Header / Body / Footer parts with section groups and theme global setting to apply your local fonts
[Demo](https://github.com/benzookapi/shopify-barebone-theme-sample/assets/899580/d40586e7-1cd2-42fd-a1c4-33f3fb9add99)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/section-groups)
- [Get the code](../blob/main/layout/theme.liquid)

# [Templates](https://shopify.dev/docs/themes/architecture/templates)

## Home (index), collection, product, cart page editing
[Demo](https://github.com/benzookapi/shopify-barebone-theme-sample/assets/899580/ae6dcca5-8644-4319-b969-776398afea08)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/templates/json-templates)
- [Get the code](../blob/main/templates/index.json)

## Gift card template which is not a JSON, but a Liquid file separated from others
[Demo](https://github.com/benzookapi/shopify-barebone-theme-sample/assets/899580/64e8cdf0-f186-4fc8-bf39-b8c9cfb05612)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/templates/gift-card-liquid)
- [Get the code](../blob/main/templates/gift_card.liquid)

# [Sections](https://shopify.dev/docs/themes/architecture/sections)

## How sections and blocks work
[Demo](https://github.com/benzookapi/shopify-barebone-theme-sample/assets/899580/ab13b0dd-3ec0-41be-a190-eff18e04dfb2)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/sections/section-schema)
- [Get the code](../blob/main/sections/home_page.liquid)
- *Note that section insertion is handled by the theme editor based on its template json configuration, but blocks are by your section liquid code.

## How section schema settings get changed with dynamic sources and applied to the storefront
[Demo](https://github.com/benzookapi/shopify-barebone-theme-sample/assets/899580/783fc6d9-51eb-43be-b3fe-945ed7f30d70)
- [Dev. doc](https://shopify.dev/docs/themes/best-practices/templates-sections-blocks)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/settings/dynamic-sources)
- [Get the code](../blob/main/sections/product.liquid)

## Work with theme app extensions
[Demo](https://github.com/benzookapi/shopify-barebone-theme-sample/assets/899580/3e964914-c78b-4a21-99e2-868cb3e3c735)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/sections/app-blocks)
- [Get the code](../blob/main/sections/product.liquid)

## Work with line item properties, selling plans, cart notes and attributes
[Demo](https://github.com/benzookapi/shopify-barebone-theme-sample/assets/899580/d46b2fb2-1ad9-4f04-a219-66ff151415df)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/templates/product)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/templates/cart)
- [Get the code](../blob/main/sections/product.liquid)
- [Get the code](../blob/main/sections/cart.liquid)

## Work with store contextualization for B2B
[Demo](https://github.com/benzookapi/shopify-barebone-theme-sample/assets/899580/db67153e-ab58-4173-ac82-3dc997611ab2)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/section-groups#contextual-section-groups)
- [Get the code](../blob/main/sections/header_group.context.b2b.json)

## How to create a portable section with section index and location
[Demo](https://github.com/benzookapi/shopify-barebone-theme-sample/assets/899580/30af3d88-93b8-4f57-b0a3-a4bb3ca14d9f)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/sections/section-schema#presets)
- [Dev. doc](https://shopify.dev/docs/api/liquid/objects/section)
- [Get the code](../blob/main/sections/list-collections.liquid)
- [Get the code](../blob/main/snippets/section_title.liquid)
- See [TIPS](../#tips), too

# [Internationalization](https://shopify.dev/docs/themes/markets)

## Theme editor localization
[Demo](https://github.com/benzookapi/shopify-barebone-theme-sample/assets/899580/7d934318-9f51-41af-b1ca-0926e35a0a8d)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/locales/schema-locale-files)
- [Get the code](../blob/main/locales/en.default.schema.json)

## Storefront localization
[Demo](https://github.com/benzookapi/shopify-barebone-theme-sample/assets/899580/f73eeada-be6a-4ce5-8892-7166e0f3bbb9)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/locales/storefront-locale-files)
- [Get the code](../blob/main/locales/en.default.json)
- See [TIPS](../#tips), too

## Currency change
[Demo](https://github.com/benzookapi/shopify-barebone-theme-sample/assets/899580/0519a47a-d565-472b-94e0-734414c20d38)
- [Dev. doc](https://shopify.dev/docs/themes/markets/multiple-currencies-languages)
- [Get the code](../blob/main/sections/header.liquid)
- See [TIPS](../#tips), too

# [Site navigation](https://shopify.dev/docs/themes/navigation-search)

## Storefront search
[Demo](https://github.com/benzookapi/shopify-barebone-theme-sample/assets/899580/5cd65a8b-05b5-4faa-8b3a-148fe4a8d62f)
- [Dev. doc](https://shopify.dev/docs/themes/navigation-search/search)
- [Get the code](../blob/main/sections/header.liquid)

# [Ajax API](https://shopify.dev/docs/api/ajax)

## Product recommendation
[Demo](https://github.com/benzookapi/shopify-barebone-theme-sample/assets/899580/a213f618-787b-4f01-9f32-3246725d28be)
- [Dev. doc](https://shopify.dev/docs/api/ajax/reference/product-recommendations)
- [Get the code](../blob/main/sections/product.liquid)
- See [TIPS](../#tips), too

