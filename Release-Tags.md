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

# \@alpha

See <https://api-extractor.com/pages/tsdoc/tag_alpha/>

## \@alpha Guidance

_Guidance for_ alpha _APIs is forthcoming. Check back soon._

# \@internal

See <https://api-extractor.com/pages/tsdoc/tag_internal/>

## \@internal Guidance

APIs should be marked as `@internal` if they **are not** intended for use outside of our repository.

When considering if an API should be surfaced as _internal_ consider the following:

-   Does it really need to be exposed at all?
    Do multiple packages in our repo need access to it?
    If not, consider making the API private to only the package that needs it.