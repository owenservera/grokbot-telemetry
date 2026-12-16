# sandbox_telemetry_parse — 2026-12-16 18:17:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3891179 lines=8481
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3794 |
| `process_role_sample` | 3794 |
| `store_fuse_start` | 883 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 3794} |
| `chromeGpuPssKb` | {'int': 3794} |
| `chromeOtherPssKb` | {'int': 3794} |
| `chromeProcesses` | {'int': 3794} |
| `chromeProfiles` | {'int': 3794} |
| `chromeRendererMaxPssKb` | {'int': 3794} |
| `chromeRendererPssKb` | {'int': 3794} |
| `chromeRenderers` | {'int': 3794} |
| `chromeTabs` | {'int': 3794} |
| `chromeTabsProbedProfiles` | {'int': 3794} |
| `chromeUtilityPssKb` | {'int': 3794} |
| `desktopPssKb` | {'int': 3794} |
| `hostPssKb` | {'int': 3794} |
| `kind` | {'str': 3794} |
| `memAvailableKb` | {'int': 3794} |
| `memTotalKb` | {'int': 3794} |
| `otherPssKb` | {'int': 3794} |
| `processes` | {'int': 3794} |
| `pssFallbackProcesses` | {'int': 3794} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3794} |
| `boundedLogPssKb` | {'int': 3794} |
| `boxNodeOtherPssKb` | {'int': 3794} |
| `cookiePersistPssKb` | {'int': 3794} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3794} |
| `execDaemonWindowProcesses` | {'int': 3794} |
| `execDaemonWindowPssKb` | {'int': 3794} |
| `kind` | {'str': 3794} |
| `playwrightServerPssKb` | {'int': 3794} |
| `playwrightWorkerPssKb` | {'int': 3794} |
| `sandHostPssKb` | {'int': 3794} |
| `sessionSyncPssKb` | {'int': 3794} |
| `supervisorPssKb` | {'int': 3794} |
| `uaGovernorPssKb` | {'int': 3794} |
| `unrecognizedNodeProcesses` | {'int': 3794} |
| `unrecognizedNodePssKb` | {'int': 3794} |
| `webBotAuthPssKb` | {'int': 3794} |
| `windowRouterPssKb` | {'int': 3794} |
| `xfcePanelPssKb` | {'int': 3794} |
| `xvfbPssKb` | {'int': 3794} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 883} |
| `kind` | {'str': 883} |
| `source` | {'str': 883} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3794 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
