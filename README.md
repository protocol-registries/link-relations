# Link Relation Type Registration Requests

This repository's issues list manages requests to add and change entries in the [link relation type IANA registry](https://www.iana.org/assignments/link-relations/). Please note our [contribution terms](.github/CONTRIBUTING.md).

Your [Experts](https://tools.ietf.org/html/rfc8126#section-4.6) are currently [@algermissen](https://github.com/algermissen), [@mnot](https://github.com/mnot), and [@reschke](https://github.com/reschke).

To request registration of a new relation type (or a change to an existing one), you can:

* [File an issue](https://github.com/protocol-registries/link-relations/issues/new/choose) (preferred), or
* Send e-mail to [the link-relations mailing list](https://www.ietf.org/mailman/listinfo/link-relations).

See [RFC8288](https://tools.ietf.org/html/rfc8288) for more information about link relations; in particular, the [requirements for registered relation types](https://tools.ietf.org/html/rfc8288#registered). Note that a [specification is required](https://tools.ietf.org/html/rfc8126#section-4.6).

Once approved, your request will be incorporated into the IANA registry, whereupon it will be officially registered.

## When to Register

Generally, a registration request should be made when your document is mature enough for wide review. 

If your reference is an Internet-Draft, that means when it's adopted by a stream (e.g., the IETF stream, the Independent stream), not beforehand.

If your reference is in another standards body, a request can be made before the document is finalised.

If your reference is from an Open Source project, community or commerical group, a request can be made once your document becomes public, but anticipatory requests are discouraged, and may be refused or delayed.

## Choosing a Relation Name

Relations that are not defined by standards are encouraged to use a name that includes that use (or an abbreviation) as a prefix; for example, if the Foo Application needs a description relation, it might use `foo-desc`; `description` is too generic. Broadly applicable field names that are not standards-defined may be refused registration.

## Describing Link Relations

There are many ways to fill out the `description` field, but in general it's good if it aligns with the terminology in [RFC8288](https://tools.ietf.org/html/rfc8288). Some examples:

* Refers to a resource that can be used to `verb` the link's context.
* The target IRI points to a resource where a `descriptor` resource for the link context can be obtained.
* Refers to a resource providing `descriptor` about the link's context.

## Suitable Specification References

This registry requires a stable reference for a specification document. Publication by a recognised open standards body is preferred; however, publication by established Open Source projects (i.e., those that demonstrate a community that's commited to ongoing support), community and commercial organisations are also accepted, provided that they have a reaonable plan to promote specification stability.

Specifications that are hosted on single-purpose Web sites or GitHub repositories are not eligible for registration unless they demonstrate significant deployment and/or community buy-in. In particular, single-owner GitHub repositories are not suitable specification references.

The specification document must define the registered value as a link relation. Requests to register terms specified for other purposes will be rejected.

