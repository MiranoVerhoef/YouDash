# Releases and public publishing

## Repository boundaries

This is a fresh, standalone repository. Only the integration, build tools, docs, harness source, artwork, and attributed upstream snapshot belong here. Local signing assets, input files, generated app bundles, diagnostics, unrelated app projects, and development history do not.

## Prepare artifacts

```sh
python3 scripts/build_carplay.py --compile-only
python3 scripts/package_release.py
python3 scripts/audit_release.py . --artifact release/YouDash-v0.1.0-build-kit.zip
```

Use an unsigned integration module and a source/patch kit as the default redistributable artifacts. Document the user's own input and signing requirements. For a private unsigned IPA, build using `--unsigned`, then audit the entire archive. Do not upload a personal signed app or simply remove its outer signature while leaving nested signatures/profiles.

Audit both source and every artifact. Reject profiles, certificates/private keys, credential patterns, device IDs, personal home-directory paths, and signed code. Also scan locally for your own names, private bundle IDs, certificate names, and team IDs; generic scanners cannot recognize every personal identifier. Do not put those private identifiers into a committed scanner configuration.

Include SHA-256 sums and a machine-readable manifest recording actual/reported versions and source revision. Do not publish profile UUIDs, device lists, signer identities, or account exports.

## Public launch preparation

Keep the repository private until its owner explicitly changes visibility. While private, search engines cannot index its README. Repository name/description/topics and an original social image are prepared for discoverability after publication, not a guarantee of reach.

Before a public launch:

- Review third-party binary distribution rights separately from the GPL source.
- Prefer a source/module release and user-supplied application input.
- Add an account-free, cropped demo captured with permission; label illustrations accurately.
- Keep claims concrete: native interface/player, controller handoff, responsive layouts. Do not claim “first,” universal compatibility, entitlement approval, or guaranteed playback without evidence.
- Re-run the source, history, and artifact privacy audit.

Draft public announcement:

> YouDash brings the native YouTube interface to a CarPlay display: responsive browsing, an on-screen keyboard, and video with a queue beside it. The integration source and reproducible build instructions are available. Experimental, with documented signing and compatibility requirements.

## Automated builds in this fork

The [release workflow](https://github.com/MiranoVerhoef/YouDash/actions/workflows/upstream-release.yml) checks the tip of `sa4hnd/YouDash:main` every 30 minutes. Several upstream commits between checks produce one build of the latest commit. A published `upstream-<commit SHA>` prerelease skips future builds of that revision. Use **Run workflow** to check immediately. GitHub can delay scheduled runs or disable them after 60 days without repository activity.

Each successful run publishes the source kit, unsigned module, release manifest, and checksums. The manifest identifies the exact upstream revision and the kit contains that revision's source. GitHub's automatic source archives come from the fork's release tag.

### AltStore Classic

To prepare an IPA for personal sideloading, follow [Produce an unsigned IPA](BUILD.md#produce-an-unsigned-ipa) using the release kit's source and your own authorized YouTube + YouMod input. The public build kit contains no IPA. A public [AltStore Classic source](https://faq.altstore.io/developers/make-a-source) requires an IPA hosted by someone with redistribution rights for the full app. CarPlay video still requires an Apple provisioning profile granting `com.apple.developer.carplay-video`. Standard AltStore signing alone does not grant that entitlement.
