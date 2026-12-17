# strapi-cms

## 6.5.1

### Patch Changes

- 016d7ed: Add disableQuestions field to webinars

## 6.5.0

### Minor Changes

- c6c1922: Add the Qualtrics single type

## 6.4.0

### Minor Changes

- af92282: Update Strapi to version 5.61.0

## 6.3.1

### Patch Changes

- 915e076: Allow minimum 2 boxes in product overviews
- 6c2ef74: Prevent duplicate product names and slugs in the same locale
- 58fd3f2: Make webinar dates mandatory

## 6.3.0

### Minor Changes

- 7901bdb: Remove uniqueness constraint from slug and adjust guide schema attributes

### Patch Changes

- 8f5e42d: Fix Active campaign api call when creating a webinar on strapi

## 6.2.0

### Minor Changes

- 22c90f5: Remove AWS credentials from the S3 upload plugin configuration so Strapi can use the default AWS SDK credential provider chain (for example, an ECS task role).

## 6.1.0

### Minor Changes

- 9fc6d48: Add the spaceId field to release notes, solutions and guide versions

### Patch Changes

- c6c2121: Add script to update directory names in the database

## 6.0.1

### Patch Changes

- 58b93a6: Refactor documentHooks.ts to enhance query logic and add debug logging

## 6.0.0

### Major Changes

- 6445836: Update strapi 4 to strapi 5

### Minor Changes

- d6aa277: Support for bulk operations
- d24f8f2: Add locale management to documentHooks
- 9908fd2: Switch to middleware for solution lifecycles
- 9f5ec91: Switch from lifecycles to middleware for entities requiring product presence validation
- 45c7bf2: Fix mergin issues with main for release-notes
- abd89f2: Remove strapi-provider-upload-custom plugin
- 9f5f213: Switch to middleware for release note

### Patch Changes

- 4ca51cc: Upgrade Strapi and Koa dependencies; update README and clean command for local setup
- 70cd9e2: Remove second next() call when webinars are created
- 0ea34c3: Update guides validation to only allow guides with at least 1 version
- 241a63e: Migrating guides solutions an release notes logic from strapi v4 lifecycles to strapi 5 middleware
- d532034: Fix to webinar validation
- 0ec2387: Update strapi 5 to 5.33.3
- 3966f2a: Fix webinar documentId retrieval in validation functions
- bf2402f: refactor(webinar): implement validation and Active Campaign integration for webinars
- c439e21: Update strapi 5 version to fix issue with SEO plugin

## 5.1.1

### Patch Changes

- 2560a59: Trigger GitHub workflow on different commit based on environment

## 5.1.0

### Minor Changes

- e123cae: Add customMessagesMap single type and add showGuidesTranslationDisclaimer flag to guideVersion component
- 9e33702: Add chapters to webinar and chapter component

## 5.0.0

### Major Changes

- c620f83: Sync trigger will not generate root metadata file

## 4.7.1

### Patch Changes

- 57f1f8d: Allow same name or slug for product of different languages.

## 4.7.0

### Minor Changes

- 5baace1: Add redirectPath to tutorials

## 4.6.2

### Patch Changes

- f9cf964: Add locale handling to guide, release note, and solution lifecycle

## 4.6.1

### Patch Changes

- 205482f: Saving guides solutions and release notes triggers a entity specific update workflow

## 4.6.0

### Minor Changes

- f4ad489: Add videoOnDemandStartAt attribute to Webinars

## 4.5.0

### Minor Changes

- 705df27: Refactor GitHub workflow triggers

### Patch Changes

- 7c5fe67: Fix standardize metadata type naming from 'release-notes' to 'release_notes'

## 4.4.0

### Minor Changes

- 2f58049: Remove unused plugin from strapi cms

## 4.3.0

### Minor Changes

- 085884a: Add flag to enable filters in ApiDataList
- 974acd8: Add tags attribute to ApiData schema

### Patch Changes

- 3a397df: Add playerCoverImage to webinars
- 36ecb8a: Fix check for mainVersions to be valid for booleans and integers

## 4.2.0

### Minor Changes

- b6c85e9: Add a check in validateGuideVersion to verify that at least one version marked as main exists

### Patch Changes

- 7698e05: Update axios package from 1.6.0 to 1.12.0 and koa package from 3.0.0 to 3.0.1

## 4.1.0

### Minor Changes

- 052e553: Add flag isVisible to Product

### Patch Changes

- a9fe0ff: Enable incremental mode for the GitHub workflow trigger used for documentation synchronization
- e107a88: Remove GitHub workflow trigger on afterCreate event and add guard to skip GitHub workflow trigger activation on unpublished entities

## 4.0.0

### Major Changes

- 09dfd07: Add use case section component to overview

### Minor Changes

- 37efb9f: Add Markdown part to UseCases
- 639a70a: Edit tutorials and tutorial section in overview to show new layout
- 50d5b8f: Add new type: UseCase
- 891993d: Add Markdown part to CMS and tutorials
- 085c234: Add subtitle field to use-case
- 12a5f58: Implement new type use-case-list-page and add use-case-list-page attribute to product type

## 3.11.1

### Patch Changes

- 5c560f3: Fix environment variable name and remove ghost code

## 3.11.0

### Minor Changes

- 85e761a: Add GitHub workflow sync triggers to lifecycle hooks for guides, solutions, and release notes. When content is created or updated, it automatically triggers the sync workflow to keep the developer portal up to date.
- 0e77387: Add tags to cms and relations with Products and Tutorials
- 58aa9cb: Add boolean flag to toggle filters in tutorialListPage

### Patch Changes

- ad7a2c4: Fix error and improve getting started instructions in README
- 78f0b3e: Change node image in Dockerfile to be architecture agnostic

## 3.10.0

### Minor Changes

- 56f0b5b: Remove apiSoapUrl attribute from ApiData schema

### Patch Changes

- 1bdfc53: Update strapi version to 4.25.22

## 3.9.0

### Minor Changes

- 49de579: Add header image to webinars in cms

## 3.8.0

### Minor Changes

- e067067: Add path to wsdl files and branch field of the SOAP API specs

## 3.7.0

### Minor Changes

- 5ba3e83: Add ApiSoapDetail object in ApiData schema

## 3.6.1

### Patch Changes

- f31e464: Add product association validator to release note entity
- d7c5324: Fix webinar category icon to accept only images

## 3.6.0

### Minor Changes

- 7e6b487: Add WebinarCategory to Webinars in Strapi

### Patch Changes

- 30a529e: Fix webinar slug validation
- d2c5500: Fix webinar slug validation

## 3.5.0

### Minor Changes

- 250eaff: Remove the maximum question and answer limit from the Webinar schema

### Patch Changes

- 11ebd54: Move custom webinar route to a dedicated file
- 9e19059: Add validation to the slug field of all Strapi collections
- 038b6e8: Add a custom route to bypass lifecycle hooks when deleting webinars
- f5ea38d: Upgrade to Strapi version 4.25.20:
  - Set 18.18 as default Node.js version
  - Set fixed versions in nextjs-website/package.json to compile with node 18.18.0
  - Add 'use client' to Hero component
  - Add a workaround to avoid "Page is missing 'generateStaticParams()'" error

## 3.4.1

### Patch Changes

- 76940fc: Fix webinar slug validator

## 3.4.0

### Minor Changes

- 44d8bdd: Add ReleaseNote collection

## 3.3.0

### Minor Changes

- e9a7020: Add whatsNew object to Overview schema, add label to newsItem and refactor newsShowcase Strapi components

## 3.2.1

### Patch Changes

- 175eef7: Rename "version" to "subPath" in "components_products_url_to_guides"

## 3.2.0

### Minor Changes

- 38fc70b: Fix webinar validateSlug on update
- 82b7d4b: Add Active Campaign integration to create and delete lists when creating and deleting webinars

### Patch Changes

- fbd9da8: Refactor move ACTIVE_CAMPAIGN_INTEGRATION_ENABLED env var in getter function
- fb6d962: Fix env variable in lifecycle

## 3.1.1

### Patch Changes

- 63a2efc: Update .env.default files for strapi and nextjs, update README.md

## 3.1.0

### Minor Changes

- fd2e2c5: Remove subtitle attribute from bannerLink component

### Patch Changes

- 2f93d2d: Add environment variable to disable custom validators during Strapi's data transfer

## 3.0.1

### Patch Changes

- 8292b5b: Fix Strapi defaultLimit and maxLimit configurations

## 3.0.0

### Major Changes

- f63974f: Refactor product field and relations

### Minor Changes

- 76a8c58: Add bannerLinks attribute to QuickStartGuide, ApiData, Guide and GuideListPage schemas
- d4386b4: Add product to ApiData
- d5d1038: Add UrlReplaceMap as a single type
- 2465867: Add validation for entities having product, product is required for overview, quick start, api, tutorial, guide

### Patch Changes

- 422b067: Require all entries with a slug field to have it unique
- 4a44693: Remove unique validator from api rest detail component because of strapi bug https://github.com/strapi/strapi/issues/12541

## 2.6.1

### Patch Changes

- bae5f53: Set default value to metaViewport field in Strapi's SEO component

## 2.6.0

### Minor Changes

- e5eba2e: Add Seo component to every entity having a corresponding page

### Patch Changes

- 64292d4: Fix SEO for guide in strapi

## 2.5.0

### Minor Changes

- 9ab42ab: Add CKEditor to Tutorials' parts
- 8ecf996: Add statsSource attribute to Solution's schema in Strapi CMS

## 2.4.0

### Minor Changes

- 6547ed1: Add TutorialListPage collection
- 7378c15: Add bannerLinks attribute to overview schema in Strapi

### Patch Changes

- 13897f4: Fix the maximum number of items in Strapi's features component

## 2.3.0

### Minor Changes

- 883f999: Add guides and guide list page on Strapi
- 157dca5: Fix guide in Strapi
- e5c93b9: Add overview schema to Strapi CMS

### Patch Changes

- cd924b0: Add Product relation and fix relatedLinks attribute type in Overview schema, fix image allowedTypes in Tutorial schema and linkHref type in CardProps schema
- 5ff6c58: Remove unused product relation in guide

## 2.2.0

### Minor Changes

- f910297: Add caseHistories to Solution schema in Strapi

## 2.1.0

### Minor Changes

- d6eff42: Quotes removed from tutorials model, fix issue with tutorial storybook
- fda7539: Add RelatedResources component and add relatedResources attribute to Strapi's Webinar entity
- 280feb7: Add QuestionAndAnswer component and add questionsAndAnswers field to Webinar schema

### Patch Changes

- 6023f15: Set title and text attributes as optional in Alert schema

## 2.0.0

### Major Changes

- c24410c: Add parts on tutorial on CMS
- fc67e9c: Remove incorrect plural from SolutionsListPage on CMS

## 1.1.0

### Minor Changes

- ca97805: Update ApiData model
- 3578c57: Add shortName to Product schema

### Patch Changes

- 9eaa93f: Fix the type of the relations between solutions-products and solutions-webinars
- bc120e3: Add minimum and maximum values on solution's steps

## 1.0.0

### Major Changes

- 2c05ca2: Refactor homepage schema

### Patch Changes

- 49bc1aa: Add introductionToSteps field to Solution's schema

## 0.12.0

### Minor Changes

- 5202a75: Create ApiListPage model
- d21b4d9: Add ApiData to Strapi

### Patch Changes

- 00dfd43: Add features field on SolutionsListPage
- 9b1c6b8: Rename ApiListPage to ApiDataListPage

## 0.11.0

### Minor Changes

- b4b7c2b: Add bannerLinks to solution entity in Strapi

### Patch Changes

- efabae1: Remove bannerLinks and fix CaseHistory type in SolutionsListPage schema

## 0.10.0

### Minor Changes

- 75c2a06: Update solution steps attribute
- 004b483: Add tutorials Strapi side

## 0.9.1

### Patch Changes

- 9892f6b: Fix Strapi relations naming

## 0.9.0

### Minor Changes

- 658e9e3: Add solution to Strapi
- b00f56f: Add support for quickstart guide to Strapi
- 293f5cc: Add solutions list Page

### Patch Changes

- af00272: Add case history to Strapi

## 0.8.0

### Minor Changes

- 9376540: Add Strapi SEO Plugin

### Patch Changes

- b62267e: Add specific eslint config for strapi
- 1871794: Add custom validator for slug uniqueness
- 8bb93da: Update Strapi to version 4.24.2

## 0.7.0

### Minor Changes

- 3bfcac4: Use absolute urls for media saved on Strapi

### Patch Changes

- Updated dependencies [3bfcac4]
  - strapi-provider-upload-custom@0.2.0

## 0.6.0

### Minor Changes

- 04c921f: Rename webinar's field from textContent to bodyContent

### Patch Changes

- d5e8946: Add custom validator on webinar dates
- 813dc35: Add Strapi custom CSP rules

## 0.5.1

### Patch Changes

- d8c8e9e: Add GOOGLE_OAUTH_REDIRECT_URI env

## 0.5.0

### Minor Changes

- c0c2a65: Add subhead to hero slide
- 2ba6415: Enable login to Strapi with Google accounts
- 4bb1086: Add webinars to homepage in Strapi

## 0.4.0

### Minor Changes

- 1ed75ad: Add support for webinars

## 0.3.0

### Minor Changes

- b9e82d4: Add news-item entity and news-showcase component to Strapi CMS
- c981c40: Add Strapi configuration to accept PostgreSQL connections
- ce00c1e: Add Update Static Content plugin to Strapi to trigger static site deployment
- e435919: Add heroSlider to the homepage schema, CallToAction component and HeroSlide component to Strapi

## 0.2.0

### Minor Changes

- 1e4b96e: Set logo as required in product schema
- 68ac9bc: Add Product schema and productsShowcase component to homepage in Strapi CMS

## 0.1.0

### Minor Changes

- b0c18a7: Add Homepage content to strapi and RelatedLinks and Link components
