# sandbox_telemetry_parse — 2026-12-15 13:18:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2620313 lines=5752
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2556 |
| `process_role_sample` | 2556 |
| `store_fuse_start` | 632 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 2556} |
| `chromeGpuPssKb` | {'int': 2556} |
| `chromeOtherPssKb` | {'int': 2556} |
| `chromeProcesses` | {'int': 2556} |
| `chromeProfiles` | {'int': 2556} |
| `chromeRendererMaxPssKb` | {'int': 2556} |
| `chromeRendererPssKb` | {'int': 2556} |
| `chromeRenderers` | {'int': 2556} |
| `chromeTabs` | {'int': 2556} |
| `chromeTabsProbedProfiles` | {'int': 2556} |
| `chromeUtilityPssKb` | {'int': 2556} |
| `desktopPssKb` | {'int': 2556} |
| `hostPssKb` | {'int': 2556} |
| `kind` | {'str': 2556} |
| `memAvailableKb` | {'int': 2556} |
| `memTotalKb` | {'int': 2556} |
| `otherPssKb` | {'int': 2556} |
| `processes` | {'int': 2556} |
| `pssFallbackProcesses` | {'int': 2556} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2556} |
| `boundedLogPssKb` | {'int': 2556} |
| `boxNodeOtherPssKb` | {'int': 2556} |
| `cookiePersistPssKb` | {'int': 2556} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2556} |
| `execDaemonWindowProcesses` | {'int': 2556} |
| `execDaemonWindowPssKb` | {'int': 2556} |
| `kind` | {'str': 2556} |
| `playwrightServerPssKb` | {'int': 2556} |
| `playwrightWorkerPssKb` | {'int': 2556} |
| `sandHostPssKb` | {'int': 2556} |
| `sessionSyncPssKb` | {'int': 2556} |
| `supervisorPssKb` | {'int': 2556} |
| `uaGovernorPssKb` | {'int': 2556} |
| `unrecognizedNodeProcesses` | {'int': 2556} |
| `unrecognizedNodePssKb` | {'int': 2556} |
| `webBotAuthPssKb` | {'int': 2556} |
| `windowRouterPssKb` | {'int': 2556} |
| `xfcePanelPssKb` | {'int': 2556} |
| `xvfbPssKb` | {'int': 2556} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 632} |
| `kind` | {'str': 632} |
| `source` | {'str': 632} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2556 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
