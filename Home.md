# [Layouts](https://shopify.dev/docs/storefronts/themes/architecture/layouts)

## Header / Body / Footer parts with section groups and theme global setting to apply your local fonts
[Demo](https://user-images.githubusercontent.com/899580/268196809-d40586e7-1cd2-42fd-a1c4-33f3fb9add99.mp4)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/architecture/section-groups)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/architecture/config/settings-schema-json)
- [Get the code](../blob/main/layout/theme.liquid)
- [Get the code](../blob/main/sections/header_group.json)
- [Get the code](../blob/main/sections/footer_group.json)
- [Get the code](../blob/main/sections/header.liquid)
- [Get the code](../blob/main/sections/footer.liquid)
- [Get the code](../blob/main/config/settings_schema.json)
- [Get the code](../blob/main/assets/my_font.css.liquid)
- [Get the code](../blob/main/assets/my_js.js.liquid)

# [Templates](https://shopify.dev/docs/storefronts/themes/architecture/templates)

## Home (index), collection, product, cart, and search page editing
[Demo](https://user-images.githubusercontent.com/899580/268199790-ae6dcca5-8644-4319-b969-776398afea08.mp4)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/architecture/templates/json-templates)
- [Get the code](../blob/main/templates/index.json)
- [Get the code](../blob/main/templates/collection.json)
- [Get the code](../blob/main/templates/product.json)
- [Get the code](../blob/main/templates/cart.json)
- [Get the code](../blob/main/templates/search.json)
- [Get the code](../blob/main/sections/home_page.liquid)
- [Get the code](../blob/main/sections/collection.liquid)
- [Get the code](../blob/main/sections/product.liquid)
- [Get the code](../blob/main/sections/cart.liquid)
- [Get the code](../blob/main/sections/search.liquid)

## Gift card template which is not a JSON, but a Liquid file separated from others
[Demo](https://user-images.githubusercontent.com/899580/268201447-64e8cdf0-f186-4fc8-bf39-b8c9cfb05612.mp4)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/architecture/templates/gift-card-liquid)
- [Get the code](../blob/main/templates/gift_card.liquid)

# [Sections](https://shopify.dev/docs/storefronts/themes/architecture/sections)

## How sections and section-local blocks work
[Demo](https://user-images.githubusercontent.com/899580/268204557-ab13b0dd-3ec0-41be-a190-eff18e04dfb2.mp4)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/architecture/sections/section-schema)
- [Get the code](../blob/main/sections/home_page.liquid)
- [Get the code](../blob/main/templates/index.json)

## How theme blocks work
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/architecture/blocks)
- [Get the code](../blob/main/sections/home_theme_blocks.liquid)
- [Get the code](../blob/main/sections/product_inventory.liquid)
- [Get the code](../blob/main/blocks/link_card.liquid)
- [Get the code](../blob/main/blocks/collection_card.liquid)
- [Get the code](../blob/main/blocks/product_card.liquid)
- [Get the code](../blob/main/blocks/inventory_block.liquid)

## How section schema settings get changed with dynamic sources and applied to the storefront
[Demo](https://user-images.githubusercontent.com/899580/268211274-783fc6d9-51eb-43be-b3fe-945ed7f30d70.mp4)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/best-practices/templates-sections-blocks)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/architecture/settings/dynamic-sources)
- [Get the code](../blob/main/sections/product.liquid)

## Work with theme app extensions
[Demo](https://user-images.githubusercontent.com/899580/268217781-3e964914-c78b-4a21-99e2-868cb3e3c735.mp4)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/architecture/sections/app-blocks)
- [Get the code](../blob/main/sections/product.liquid)

## Work with line item properties, selling plans, cart notes and attributes
[Demo](https://user-images.githubusercontent.com/899580/268228509-d46b2fb2-1ad9-4f04-a219-66ff151415df.mp4)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/architecture/templates/product)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/architecture/templates/cart)
- [Get the code](../blob/main/sections/product.liquid)
- [Get the code](../blob/main/sections/cart.liquid)

## Work with store contextualization for B2B
[Demo](https://user-images.githubusercontent.com/899580/268231898-db67153e-ab58-4173-ac82-3dc997611ab2.mp4)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/architecture/section-groups#contextual-section-groups)
- [Dev. doc](https://shopify.dev/docs/api/liquid/objects/company)
- [Get the code](../blob/main/sections/header_group.context.b2b.json)
- [Get the code](../blob/main/sections/header_group.json)
- [Get the code](../blob/main/sections/company.liquid)

## How to create a portable section with section index and location
[Demo](https://user-images.githubusercontent.com/899580/270356872-30af3d88-93b8-4f57-b0a3-a4bb3ca14d9f.mp4)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/architecture/sections/section-schema#presets)
- [Dev. doc](https://shopify.dev/docs/api/liquid/objects/section)
- [Get the code](../blob/main/sections/list-collections.liquid)
- [Get the code](../blob/main/snippets/section_title.liquid)

# [Internationalization](https://shopify.dev/docs/storefronts/themes/markets)

## Theme editor localization
[Demo](https://user-images.githubusercontent.com/899580/268477363-7d934318-9f51-41af-b1ca-0926e35a0a8d.mp4)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/architecture/locales/schema-locale-files)
- [Get the code](../blob/main/locales/en.default.schema.json)
- [Get the code](../blob/main/locales/ja.schema.json)

## Storefront localization
[Demo](https://user-images.githubusercontent.com/899580/268477545-f73eeada-be6a-4ce5-8892-7166e0f3bbb9.mp4)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/architecture/locales/storefront-locale-files)
- [Get the code](../blob/main/locales/en.default.json)
- [Get the code](../blob/main/locales/ja.json)
- [Get the code](../blob/main/snippets/hello.liquid)

## Currency change
[Demo](https://user-images.githubusercontent.com/899580/268477696-0519a47a-d565-472b-94e0-734414c20d38.mp4)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/markets/multiple-currencies-languages)
- [Get the code](../blob/main/sections/header.liquid)
- [Get the code](../blob/main/assets/my_js.js.liquid)

# [Site navigation](https://shopify.dev/docs/storefronts/themes/navigation-search)

## Storefront search
[Demo](https://user-images.githubusercontent.com/899580/268477921-5cd65a8b-05b5-4faa-8b3a-148fe4a8d62f.mp4)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/navigation-search/search)
- [Dev. doc](https://shopify.dev/docs/api/liquid/objects/search)
- [Get the code](../blob/main/sections/header.liquid)
- [Get the code](../blob/main/sections/search.liquid)
- [Get the code](../blob/main/templates/search.json)

# [Ajax API](https://shopify.dev/docs/api/ajax)

## Product recommendation
[Demo](https://user-images.githubusercontent.com/899580/268478090-a213f618-787b-4f01-9f32-3246725d28be.mp4)
- [Dev. doc](https://shopify.dev/docs/api/ajax/reference/product-recommendations)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/product-merchandising/recommendations)
- [Dev. doc](https://shopify.dev/docs/api/section-rendering)
- [Get the code](../blob/main/sections/product.liquid)
- [Get the code](../blob/main/sections/recommendations.liquid)

# Other effective use cases

## Customer-specific product filtering with metafields (member-only storefront)
[Demo](https://github.com/user-attachments/assets/7b5f8c67-ead2-47ff-83d9-fd132f1f96f7)
- [Dev. doc](https://shopify.dev/docs/apps/custom-data/metafields)
- [Dev. doc](https://shopify.dev/docs/api/liquid/objects/metafield)
- [Get the code](../blob/main/sections/customer_filtered_collection.liquid)
- [Get the code](../blob/main/sections/customer_filtered_search.liquid)
- [Get the code](../blob/main/docs/customer-filtered-storefront.md)

## Breadcrumb menu with collections, product categories, and metafields
[Demo](https://github.com/user-attachments/assets/d0950720-6bdf-42c1-b5e2-683ed9552cf5)
- [Dev. doc](https://shopify.dev/docs/storefronts/themes/navigation-search/navigation)
- [Dev. doc](https://shopify.dev/docs/api/liquid/objects/linklist)
- [Dev. doc](https://shopify.dev/docs/api/liquid/objects/taxonomy_category)
- [Dev. doc](https://shopify.dev/docs/apps/custom-data/metafields)
- [Dev. doc](https://shopify.dev/docs/api/admin-graphql/latest/mutations/collectionCreate)
- [Get the code](../blob/main/sections/breadcrumbs.liquid)
- [Get the code](../blob/main/snippets/breadcrumbs.liquid)
- [Get the code](../blob/main/docs/breadcrumbs.md)
- [Get the code](../blob/main/docs/setup-breadcrumb-taxonomy.js)