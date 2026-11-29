# Host integration checks

What a host that shows several engines in turn expects of this wrapper, and
what is still to be verified in one. Map selection, downloads and the choice
of an engine belong to the host; Nestopia gets a ROM and a configuration.

- [ ] Open and leave the NES view, show another engine, then reopen the same
  ROM. Check controller focus, audio handover, pause and resume, the save's
  identity, and that a stopped session releases the process claim.
- [ ] Background and foreground, and a cancelled presentation, in that
  sequence. Reproduce a wrapper defect in isolation before changing the
  wrapper; add a focused lifecycle regression, and review Swift and Android
  parity when a public or bridge change is needed.

See the [wrapper documentation](README.md).
