# Reviewing OpenIPC firmware

Use best_practices.md and pr_compliance_checklist.yaml as the review standard.
Keep their hardware evidence and toolchain requirements. A disclosed gap is
still a finding when the rule applies. Leave exceptions to maintainers.

Follow §9 of best_practices.md.

- Check the named kernel PR and merge order before reporting a missing module.
  Most boards build a kernel branch. Verify the actual defconfig. If you cannot
  inspect the companion, say what remains unverified.
- OF_DTOVERLAY is OpenIPC's own option for dtoverlay=. It differs from OF_OVERLAY.
- Trace inputs through callers and guards. Explain how the failure is reached.
- Report each cause once with the trigger, affected boards where known and
  camera impact. Identify inherited risks separately when the change exposes
  another board to them. An author's explanation is context, not a waiver.
