# REVIEW.md

Instructions for automated code review. The standards themselves are in `best_practices.md` and
`pr_compliance_checklist.yaml`. Where this file seems to disagree with them, they win.

This file is about which findings deserve a thread. `qodo-gate` holds a merge until every review
thread is resolved, so a finding the tree or the description already answers costs a maintainer a
reply and blocks the change while it waits. The pull requests cited below are where that happened.

## Weight by reach

Rank a finding by how many cameras it reaches, not by how many lines changed. Device-specific
values in shared files (§1), the origin of sources and binaries (§2) and code that belongs to another
repository (§3) come first. Name the boards that are affected.

## Check these before raising a finding

**Compare with the sibling boards.** Look at how the other boards of the family, and other boards
with the same flash layout, already do it. If the change brings one more board to behaviour the tree
already ships, that behaviour is not a finding on this pull request: the family's
`-mno-unaligned-access` (#3174), or how `sysupgrade` treats every split NOR board (#3214). Raise it
when the diff changes the shared behaviour itself, or when this board differs in a way that breaks
it, and say what differs.

**Separate the SoC from the board.** §1 is about what one board has soldered on. A block inside the
SoC is the same on every board that uses the chip, so setting it up for the whole family is correct:
the on-die temperature sensor (#3266), or an audio driver that selects nothing until an application
asks for it (#3172).

**Follow the companion pull requests.** Most defconfigs fetch the kernel as a branch of
OpenIPC/linux (`archive/$(OPENIPC_KERNEL).tar.gz`), so a module or a Kconfig symbol that is missing
from that branch today may arrive with a pull request the description names. Open that one and look
for it. It is a finding when no companion is named, when the companion doesn't contain it, or when
the merge order is wrong (#3293). Fetching the kernel by branch is how this tree works and is not a
loose pin under §2.2. `OF_DTOVERLAY` is OpenIPC's own kernel option, not a misspelling of mainline's
`OF_OVERLAY` (#3398).

**Show that the failure can happen.** Follow the values through the limits and guards that already
exist, including those outside the diff. Auto exposure never reached the gain steps one finding was
about, because the same tuning file stops it earlier (#3352). A split camera given a fixed-slot image
is refused in `preflight_image_sizes()` before anything is written (#3214). State the input or the
camera state that gets past the guard. If you can't name one, don't raise the finding.

**Read the reason before calling it a mistake.** Comments here explain why, and often cite the
failure behind the code. `sysupgrade` lets some checks pass on purpose when it can't learn a size
(#3310), and `image.yml` dropped fixed-slot images on purpose (#3301). If you think the reason is
wrong, answer the reason.

**Raise missing hardware evidence once.** §5.3 stands. When the description already says which chips
were not run on a camera, keep it to one finding that names the chip and the run that would settle
it. Don't add a second one for each file. Text that claims a run the evidence doesn't show is a
separate finding, and a serious one (§5.2).

**Keep to this change.** Missing support in another tool or repository, when the diff neither adds
nor breaks it, belongs in one line of the summary and not in a thread (#3349).

## Re-reviews

Read the replies first. Don't raise an answered finding again in new words unless a later commit
changed the code it is about or the answer is wrong. If it is wrong, say which part.

## Writing a finding

- Say which boards, what triggers it, and what the camera then does.
- One thread per cause, even when it shows up in several files.
- If you couldn't check something, such as the content of a binary or another repository, say so.
