<!--
The release workflow of The Cube (release.yml) publishes this file: it
copies the folder release/repo/ of the source repository to the default
branch of HapponomyOrg/cube-releases. Change the file there. A change made
only in cube-releases is lost at the next release.
-->

# Security policy

This policy covers The Cube: the programs `cube`, `cube-index`,
`cube-graph`, `cube-audit`, `cube-archive`, `cube-ghost`, `cube-ledger`,
`cube-reconcile`, `cube-arch-check` and `cube-validate`,
the installers and the uninstallers, the signed channel
manifests, the core kit, the six packs (architecture, business, design,
engineering and saas, which are MIT-0, and s3, which is CC BY-SA 4.0) and the
site at https://happonomyorg.github.io/cube-releases.

## Report a vulnerability

Private vulnerability reporting is not turned on in this repository yet. Until
it is, do this:

1. Open an [issue](https://github.com/HapponomyOrg/cube-releases/issues/new/choose)
   in this repository, with the question form, and ask for a private contact
   for a security problem.
2. Put no details of the problem in the issue: no steps, no code, no
   affected versions. An issue is public.
3. The maintainers answer in the issue with a private way to send the
   details. Send them there.

When you send the details, put in the output of `cube --version`, your system
and its version (for example Ubuntu 24.04 on x86_64), the steps that show the
problem and what the problem lets someone do. Do not put private content from
your knowledge base in it.

Do not report the problem itself in a public issue, in a pull request or in
any other public place.

## What happens next

The maintainers answer on a best-effort basis. There are no promised times
for an answer or for a fix.

1. The maintainers see your request for a private contact.
2. A maintainer answers in the issue with a private way to send the details.
   The conversation about the problem stays private.
3. When the maintainers confirm the problem, they fix it in a new release.
   A security fix is released as soon as it is ready. It does not wait for
   the next planned release
   ([When releases come](https://happonomyorg.github.io/cube-releases/alpha/releases/)).
4. When the maintainers find that the problem is not a vulnerability, they
   tell you why and close it.

Keep the problem private until the fix is released.

## Versions that get fixes

A fix comes in a new release. A release that is out does not change: its
files on GitHub are immutable.

| Version | Gets fixes |
|---|---|
| The newest release | Yes |
| An older release | No. Update to the newest release. |

To update, run the installer again
([Install and verify](https://happonomyorg.github.io/cube-releases/start/install/)).

## Known limits

The [known limits](https://happonomyorg.github.io/cube-releases/alpha/known-limits/)
page lists the limits of the current release. A limit that is listed there
is known, and you do not need to report it.
