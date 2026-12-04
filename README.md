# Take Punch

![Sword-billed hummingbird](vendor/take_punch/assets/logo.png)

Punch a recording in and out on a monotonic sample clock and retain the captured duration.

Audio, images and video · framework · 0.1.3

Framework bird: Sword-billed hummingbird.

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-take-punch](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-take-punch.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-take-punch)

## Drive the workflow

Start with `take_punch_start()`. For each event call `take_punch_step(snapshot, event, value)`, persist the returned snapshot, and dispatch `take_punch_command(snapshot)` to your application’s adapter. The host owns I/O, event ordering, duplicate detection and durable command delivery. A matching event produces one command. Rejected events retain the phase and saved quantity. An invalid snapshot yields an empty vector.

The snapshot contains phase ID, saved quantity and last command ID. Event values are whole numbers from zero through one billion. In the table, **x** is the event value and **r** is the saved quantity. Rules match in listed order. To validate a whole history without running effects use `take_punch_replay(events, values)`. It returns the final snapshot or an empty vector on rejection.

| Current phase | Event | Guard | Next phase | Command | New quantity |
|---|---|---|---|---|---|
| idle | cue | always | cued | remember_marker | x |
| cued | punch | x>=r | recording | start_capture | x |
| recording | out | x>r | captured | stop_capture | x-r |
| captured | discard | always | idle | drop_take | 0 |
| captured | keep | always | saved | catalog_take | r |

Phase IDs in order from zero: idle, cued, recording, captured, saved.

## Replay your own events

After installing the demo, run the following from its directory. Supply alternating event names and integer values. The command prints each requested action and exits with status 1 at the first rejected transition, or 2 for malformed arguments.

```sh
blyxc native-run main.blyx -- cue 90 punch 100 out 130 keep 0
```

## Run this checkout

Run `blyxc native-run main.blyx` to reproduce `expected.txt`. Run `blyxc native-run checks.blyx` and compare the complete output with `checks-expected.txt`.

## Try the published project

```sh
nest demo take_punch@0.1.2
blyxc native-run take_punch-demo/main.blyx
```

Install with `nest add take_punch@0.1.2` and import `vendor::take_punch::take_punch`.

Maintained by Rahul Chaube. [Blyx](https://www.blyx-lang.space) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Sponsor](https://github.com/sponsors/Rahulchaube1)

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/take_punch/verify_install.blyx
```

On success it prints `take_punch: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the package's state transitions, rejected inputs and replay.

To call the 14 checks from your own Blyx test program, import `vendor::take_punch::verification` and call `take_punch_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `take_punch_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Resume a partially accepted event batch

Import `vendor::take_punch::batch`. Pass the current state, an event list and a parallel numeric vector to `take_punch_replay_chunk(state, events, values)`. The receipt is `[status, accepted, phase, saved, prior_action]`. Status 0 means every event was accepted. Status 1 identifies the first rejected event at the zero-based index `accepted`. Call `take_punch_resume(receipt)` to recover the last accepted checkpoint, correct the failed event and submit the remaining input. Unequal input lengths return `[2, 0]`. Invalid starting states return `[3, 0]`.

Run `blyxc native-run vendor/take_punch/batch_example.blyx` from an extracted Nest package. It accepts the `cue` event, stops at an unknown event and resumes from the checkpoint through `keep`. The final command is `catalog_take`.

<!-- blyx-window-api -->
## Retry an overlapping event window

Import `vendor::take_punch::window`. Start with `take_punch_cursor()`, then pass the cursor, the first zero-based offset, the events and their values to `take_punch_replay_window`. Store the returned cursor with your application checkpoint. Resending all or part of the same immutable stream skips every already accepted offset. Give each independent stream its own cursor.

The result contains status, the next absolute offset and the three fields of the framework's state. Status 0 accepts the window, 1 points to the first rejected event, 2 reports a gap and 3 reports an invalid range or unequal input lengths. Offsets fit exactly through 9,007,199,254,740,991. An invalid checkpoint yields an empty vector. The example replays 4 events twice and ends at offset 4 both times.
