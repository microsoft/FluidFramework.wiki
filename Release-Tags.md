<!--- Copyright (C) Microsoft Corporation. All rights reserved. -->

Release tags can be used to explicitly denote the classification of release an annotated API is intended to be included with.

Note: at most one release tag may appear within a single TSDoc comment.

# \@public

See <https://api-extractor.com/pages/tsdoc/tag_public/>

## \@public Guidance

APIs should be marked as `@public` if they are intended for general use.
Modifications to _public_ APIs are subject to our standard stability guarantees.

-   See [Breaking vs Non-breaking Changes](https://github.com/microsoft/FluidFramework/wiki/Breaking-vs-Non-breaking-Changes) for more details about our stability guarantees.

# \@beta

See <https://api-extractor.com/pages/tsdoc/tag_beta/>

## \@beta Guidance

_Guidance for_ beta _APIs is forthcoming. Check back soon._

# [@alpha](https://api-extractor.com/pages/tsdoc/tag_alpha/)

We currently reserve the `@alpha` tag for APIs currently used by our existing internal (Microsoft) partners, which we do not want to support publicly.
Long term, the intention is to further refine our _public_ API surface and to help our internal partners migrate to it.

It is important to note that this is a deviation from the typical meaning of `alpha`.
As we have success migrating our internal partners _off_ of these APIs, we may eventually reclaim the `@alpha` tag for its general meaning.
But for now, this tag means something special to the Fluid Framework.

## Stability Guarantees

The agreement we have come to with our internal (Microsoft) partners is that we reserve the right to make breaking changes to our `@alpha` APIs in `minor` releases, but not in `patch` releases.
Our current release process has us shipping `minor` releases from regularly cut release branches, so breaking changes to `@alpha` APIs may be made directly on the `main` branch.

- Remember to always add a [changeset](https://github.com/microsoft/FluidFramework/wiki/Changesets) when making breaking changes!

# [@internal](https://api-extractor.com/pages/tsdoc/tag_internal/)

We reserve the `@internal` tag to denote APIs that are only intended for use within the Fluid Framework repository.
In the future, we will begin omitting these APIs from our published packages altogether to ensure they are not visible to external consumers.

## \@internal Guidance

APIs should be marked as `@internal` if they **are not** intended for use outside of our repository.

When considering if an API should be surfaced as _internal_ consider the following:

-   Does it really need to be exposed at all?
    Do multiple packages in our repo need access to it?
    If not, consider making the API private to only the package that needs it.