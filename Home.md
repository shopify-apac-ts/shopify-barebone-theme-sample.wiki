# [Layouts](https://shopify.dev/docs/themes/architecture/layouts)

## Header / Body / Footer parts with section groups and theme global setting to apply your local fonts
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/268196809-d40586e7-1cd2-42fd-a1c4-33f3fb9add99.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T095551Z&X-Amz-Expires=300&X-Amz-Signature=561b6955d9194af531682d2909cca83e28fabb3f701b202736c6d65c80dd13a7&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=685139426)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/section-groups)
- [Get the code](../blob/main/layout/theme.liquid)

# [Templates](https://shopify.dev/docs/themes/architecture/templates)

## Home (index), collection, product, cart page editing
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/268199790-ae6dcca5-8644-4319-b969-776398afea08.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T095612Z&X-Amz-Expires=300&X-Amz-Signature=14a4a3a1da8c1b5e45e79d2c333951b53e2c30fee1dd03a78e9870d7d7ad3b9a&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=685139426)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/templates/json-templates)
- [Get the code](../blob/main/templates/index.json)

## Gift card template which is not a JSON, but a Liquid file separated from others
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/268201447-64e8cdf0-f186-4fc8-bf39-b8c9cfb05612.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T095631Z&X-Amz-Expires=300&X-Amz-Signature=3aa6e8837202a9ba439e9360de85898071f3e56feb767da3760883cf67901760&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=685139426)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/templates/gift-card-liquid)
- [Get the code](../blob/main/templates/gift_card.liquid)

# [Sections](https://shopify.dev/docs/themes/architecture/sections)

## How sections and blocks work
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/268204557-ab13b0dd-3ec0-41be-a190-eff18e04dfb2.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T095648Z&X-Amz-Expires=300&X-Amz-Signature=4354d819c8e9f1a47156107cc1903396fabc9f8535402c188059a68253200071&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=685139426)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/sections/section-schema)
- [Get the code](../blob/main/sections/home_page.liquid)
- *Note that section insertion is handled by the theme editor based on its template json configuration, but blocks are by your section liquid code.

## How section schema settings get changed with dynamic sources and applied to the storefront
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/268211274-783fc6d9-51eb-43be-b3fe-945ed7f30d70.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T095707Z&X-Amz-Expires=300&X-Amz-Signature=53199fa5ce3ac2acba7fbd9ec2d161e1b2f0bf61f3f2c3cde1c684db893ed54a&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=685139426)
- [Dev. doc](https://shopify.dev/docs/themes/best-practices/templates-sections-blocks)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/settings/dynamic-sources)
- [Get the code](../blob/main/sections/product.liquid)

## Work with theme app extensions
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/268217781-3e964914-c78b-4a21-99e2-868cb3e3c735.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T095726Z&X-Amz-Expires=300&X-Amz-Signature=e8ace232c2dd9ff587c8af64aed9ac71bfbfba8724c6be86ad310344d56030ce&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=685139426)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/sections/app-blocks)
- [Get the code](../blob/main/sections/product.liquid)

## Work with line item properties, selling plans, cart notes and attributes
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/268228509-d46b2fb2-1ad9-4f04-a219-66ff151415df.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T095746Z&X-Amz-Expires=300&X-Amz-Signature=6e4a5f592437cb6f83408fe33732bc5ab28f0abfcd1e5923100f830b3630dc5d&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=685139426)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/templates/product)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/templates/cart)
- [Get the code](../blob/main/sections/product.liquid)
- [Get the code](../blob/main/sections/cart.liquid)

## Work with store contextualization for B2B
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/268231898-db67153e-ab58-4173-ac82-3dc997611ab2.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T095801Z&X-Amz-Expires=300&X-Amz-Signature=055ba4103f8c4816c793b96f5cd471d5df6d0a08db4ca06621687e910de734e4&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=685139426)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/section-groups#contextual-section-groups)
- [Get the code](../blob/main/sections/header_group.context.b2b.json)

## How to create a portable section with section index and location
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/270356872-30af3d88-93b8-4f57-b0a3-a4bb3ca14d9f.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T095818Z&X-Amz-Expires=300&X-Amz-Signature=24aabc0ffdb344ad45fff30b399ffd7ea39e2d7036c500fd4c6e0b98f2fed1ad&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=685139426)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/sections/section-schema#presets)
- [Dev. doc](https://shopify.dev/docs/api/liquid/objects/section)
- [Get the code](../blob/main/sections/list-collections.liquid)
- [Get the code](../blob/main/snippets/section_title.liquid)
- See [TIPS](../#tips), too

# [Internationalization](https://shopify.dev/docs/themes/markets)

## Theme editor localization
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/268477363-7d934318-9f51-41af-b1ca-0926e35a0a8d.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T095834Z&X-Amz-Expires=300&X-Amz-Signature=526eecbd14f1db058520e7d862f9605511ceef747e6c4a1cf9a5691c6533ef30&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=685139426)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/locales/schema-locale-files)
- [Get the code](../blob/main/locales/en.default.schema.json)

## Storefront localization
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/268477545-f73eeada-be6a-4ce5-8892-7166e0f3bbb9.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T095851Z&X-Amz-Expires=300&X-Amz-Signature=6698b348ba104b2fe1a4d34bf4b6ea460c51f6b4f48fefabf2e5d30915cb7d30&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=685139426)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/locales/storefront-locale-files)
- [Get the code](../blob/main/locales/en.default.json)
- See [TIPS](../#tips), too

## Currency change
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/268477696-0519a47a-d565-472b-94e0-734414c20d38.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T095908Z&X-Amz-Expires=300&X-Amz-Signature=a984f678265b13ca427cbf206a8084fb595f3e6c002a1987f3b84630b258286b&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=685139426)
- [Dev. doc](https://shopify.dev/docs/themes/markets/multiple-currencies-languages)
- [Get the code](../blob/main/sections/header.liquid)
- See [TIPS](../#tips), too

# [Site navigation](https://shopify.dev/docs/themes/navigation-search)

## Storefront search
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/268477921-5cd65a8b-05b5-4faa-8b3a-148fe4a8d62f.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T095925Z&X-Amz-Expires=300&X-Amz-Signature=2989608eebfd62af7899a2a1c00a88425971960fcc0da3abe3e8f9b99b0983c3&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=685139426)
- [Dev. doc](https://shopify.dev/docs/themes/navigation-search/search)
- [Get the code](../blob/main/sections/header.liquid)

# [Ajax API](https://shopify.dev/docs/api/ajax)

## Product recommendation
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/268478090-a213f618-787b-4f01-9f32-3246725d28be.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T095941Z&X-Amz-Expires=300&X-Amz-Signature=96ce51f17a06f151abf91a285c48c60b32ffad160150248e39b4a223567073e8&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=685139426)
- [Dev. doc](https://shopify.dev/docs/api/ajax/reference/product-recommendations)
- [Get the code](../blob/main/sections/product.liquid)
- See [TIPS](../#tips), too

# Other effective use cases

## Customer-specific product filtering with metafields (member-only storefront)
[Demo](https://github.com/user-attachments/assets/7b5f8c67-ead2-47ff-83d9-fd132f1f96f7)
- [Dev. doc](https://shopify.dev/docs/api/liquid/objects/metafield)
- [Get the code](../blob/main/sections/customer_filtered_collection.liquid)
- [Get the code](../blob/main/sections/customer_filtered_search.liquid)
- *A customer metafield (`custom.access_code`) is matched against a product list metafield (`custom.access_codes`). Only products containing the customer's code are displayed on collection and search pages, enabling a member-only storefront experience using pure Liquid — no app required.*

## Breadcrumb menu with collections, product categories, and metafields
[Demo](https://github.com/user-attachments/assets/d0950720-6bdf-42c1-b5e2-683ed9552cf5)
- [Dev. doc](https://shopify.dev/docs/themes/navigation-search/navigation)
- [Dev. doc](https://shopify.dev/docs/api/liquid/objects/linklist)
- [Dev. doc](https://shopify.dev/docs/api/liquid/objects/taxonomy_category)
- [Dev. doc](https://shopify.dev/docs/apps/build/metafields)
- [Dev. doc](https://shopify.dev/docs/api/admin-graphql/latest/mutations/collectionCreate)
- [Get the code](../blob/main/sections/breadcrumbs.liquid)
- [Get the code](../blob/main/snippets/breadcrumbs.liquid)
- [Get the code](../blob/main/docs/setup-breadcrumb-taxonomy.js)
- *A single Liquid breadcrumb section renders hierarchy-aware navigation across storefront pages. Product trails resolve from Shopify product categories, `custom.breadcrumb_collections` metafields, or a fallback navigation menu, with JSON-LD `BreadcrumbList` structured data included without requiring an app.*

