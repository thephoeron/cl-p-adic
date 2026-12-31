# CL-P-ADIC

A planned portable library of p-adic numbers for Common Lisp. Every number says
how many of its digits are known, and every operation says how many are left.

**Status: pitch only. No code yet.** The pitch is the starting point for
building the library later with Claude Code.

- [PITCH.md](PITCH.md): the approved pitch, with the design, the trials, the
  premises checked, and the sources.
- [BUILD-PLAN.md](BUILD-PLAN.md): the implementation plan as milestones,
  features and tasks.
- [SURVEY.md](SURVEY.md): the novelty survey (metadata only) of prior art in
  Common Lisp and other languages.

## What 0.1 is to do

- **Numbers of stated precision** in ℚ_p, with arithmetic that follows the
  precision, and Lisp's rationals taken as exact.
- **Lifting:** roots by Hensel's lemma, square roots with p = 2 as its own case,
  Teichmüller representatives, and rational reconstruction.
- **exp and log,** with an error outside their domains.
- **Numbers that compute their own digits,** which may be defined by an equation
  in themselves.

It is to be built on
[cl-power-series](https://github.com/thephoeron/cl-power-series) 0.2.

## About this library

The pitch, survey and build plan were written by Claude (Anthropic).
"the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com> proposed the
library, approved the pitch, and orchestrates and maintains the project.

## License

MIT. See [LICENSE](LICENSE).
