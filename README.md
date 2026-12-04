# Loudness Pass

![Egyptian vulture](vendor/loudness_pass/assets/logo.png)

Require a measured peak from a first pass before applying a bounded mastering target.

Audio, images and video · framework · 0.1.3

Framework bird: Egyptian vulture.

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-loudness-pass](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-loudness-pass.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-loudness-pass)

## Drive the workflow

Start with `loudness_pass_start()`. For each event call `loudness_pass_step(snapshot, event, value)`, persist the returned snapshot, and dispatch `loudness_pass_command(snapshot)` to your application’s adapter. The host owns I/O, event ordering, duplicate detection and durable command delivery. A matching event produces one command. Rejected events retain the phase and saved quantity. An invalid snapshot yields an empty vector.

The snapshot contains phase ID, saved quantity and last command ID. Event values are whole numbers from zero through one billion. In the table, **x** is the event value and **r** is the saved quantity. Rules match in listed order. To validate a whole history without running effects use `loudness_pass_replay(events, values)`. It returns the final snapshot or an empty vector on rejection.

| Current phase | Event | Guard | Next phase | Command | New quantity |
|---|---|---|---|---|---|
| idle | scan | always | measuring | analyze_peaks | 0 |
| measuring | peak | x>r | measuring | remember_peak | x |
| measuring | finish | r>0 | mixing | request_target | r |
| mixing | target | x<=r | ready | attenuate_by | r-x |
| mixing | target | x>r | ready | boost_by | x-r |
| ready | render | always | done | write_master | r |

Phase IDs in order from zero: idle, measuring, mixing, ready, done.

## Replay your own events

After installing the demo, run the following from its directory. Supply alternating event names and integer values. The command prints each requested action and exits with status 1 at the first rejected transition, or 2 for malformed arguments.

```sh
blyxc native-run main.blyx -- scan 0 peak 80 finish 0 target 65 render 0
```

## Run this checkout

Run `blyxc native-run main.blyx` to reproduce `expected.txt`. Run `blyxc native-run checks.blyx` and compare the complete output with `checks-expected.txt`.

## Try the published project

```sh
nest demo loudness_pass@0.1.2
blyxc native-run loudness_pass-demo/main.blyx
```

Install with `nest add loudness_pass@0.1.2` and import `vendor::loudness_pass::loudness_pass`.

Maintained by Rahul Chaube. [Blyx](https://www.blyx-lang.space) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Sponsor](https://github.com/sponsors/Rahulchaube1)

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/loudness_pass/verify_install.blyx
```

On success it prints `loudness_pass: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the package's state transitions, rejected inputs and replay.

To call the 16 checks from your own Blyx test program, import `vendor::loudness_pass::verification` and call `loudness_pass_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `loudness_pass_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Resume a partially accepted event batch

Import `vendor::loudness_pass::batch`. Pass the current state, an event list and a parallel numeric vector to `loudness_pass_replay_chunk(state, events, values)`. The receipt is `[status, accepted, phase, saved, prior_action]`. Status 0 means every event was accepted. Status 1 identifies the first rejected event at the zero-based index `accepted`. Call `loudness_pass_resume(receipt)` to recover the last accepted checkpoint, correct the failed event and submit the remaining input. Unequal input lengths return `[2, 0]`. Invalid starting states return `[3, 0]`.

Run `blyxc native-run vendor/loudness_pass/batch_example.blyx` from an extracted Nest package. It accepts the `scan` event, stops at an unknown event and resumes from the checkpoint through `render`. The final command is `write_master`.

<!-- blyx-window-api -->
## Retry an overlapping event window

Import `vendor::loudness_pass::window`. Start with `loudness_pass_cursor()`, then pass the cursor, the first zero-based offset, the events and their values to `loudness_pass_replay_window`. Store the returned cursor with your application checkpoint. Resending all or part of the same immutable stream skips every already accepted offset. Give each independent stream its own cursor.

The result contains status, the next absolute offset and the three fields of the framework's state. Status 0 accepts the window, 1 points to the first rejected event, 2 reports a gap and 3 reports an invalid range or unequal input lengths. Offsets fit exactly through 9,007,199,254,740,991. An invalid checkpoint yields an empty vector. The example replays 5 events twice and ends at offset 5 both times.
