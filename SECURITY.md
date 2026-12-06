# Security policy

This policy covers the repositories of the ankka family and the VOICE project, listed in
[the common policies](https://github.com/thinkmorestupidless/.github#the-repositories-these-cover).
A repository with a `SECURITY.md` of its own follows that one. The account's other public
repositories are demonstrations, forks and experiments, kept for reference and not maintained.

## Reporting a vulnerability

Report a vulnerability in private, never in a public issue, pull request or discussion: open the
repository's **Security** tab and choose **Report a vulnerability**. The report is visible only to
you and the maintainers.

`ankka.g8`, `ankka-action`, `ankka-marketplace`, `homebrew-tap` and `ankka-go` are produced from
`ankka` on a release. Report a vulnerability in any of them at
[`ankka`](https://github.com/thinkmorestupidless/ankka/security/advisories/new).

Say what you can of:

- the version or the commit, and how it was installed or run;
- what an attacker needs to begin with;
- what they gain;
- the steps, or a proof of concept.

A report in any state is better than none. If you are not sure it is a vulnerability, report it
this way and let us decide.

## What happens next

- An acknowledgement within three working days.
- Within ten working days, whether we take it as a vulnerability and what we intend to do.
- A fix in a new release, and a GitHub security advisory published with it that credits you unless
  you ask otherwise. A CVE is requested when the vulnerability warrants one.

Please keep the report private until the advisory is published, or until 90 days have passed since
you reported it, whichever comes first.

## Supported versions

A fix is made on the default branch and shipped in the next release; it is not backported. The
supported version of a repository is its most recent release, or its default branch where it has
none.

## Out of scope

- Samples and demonstrations, which are not hardened.
- What a repository's limitations page already states it does not do.
- A vulnerability in a dependency that the repository does not make reachable. Report it to the
  dependency; tell us if the repository makes it worse.
- An installation or a site someone else runs. Report that to whoever runs it.
