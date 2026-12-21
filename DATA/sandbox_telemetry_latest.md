# sandbox_telemetry_parse — 2026-12-21 21:18:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6927082 lines=15020
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6759 |
| `process_role_sample` | 6759 |
| `store_fuse_start` | 1490 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6759} |
| `chromeGpuPssKb` | {'int': 6759} |
| `chromeOtherPssKb` | {'int': 6759} |
| `chromeProcesses` | {'int': 6759} |
| `chromeProfiles` | {'int': 6759} |
| `chromeRendererMaxPssKb` | {'int': 6759} |
| `chromeRendererPssKb` | {'int': 6759} |
| `chromeRenderers` | {'int': 6759} |
| `chromeTabs` | {'int': 6759} |
| `chromeTabsProbedProfiles` | {'int': 6759} |
| `chromeUtilityPssKb` | {'int': 6759} |
| `desktopPssKb` | {'int': 6759} |
| `hostPssKb` | {'int': 6759} |
| `kind` | {'str': 6759} |
| `memAvailableKb` | {'int': 6759} |
| `memTotalKb` | {'int': 6759} |
| `otherPssKb` | {'int': 6759} |
| `processes` | {'int': 6759} |
| `pssFallbackProcesses` | {'int': 6759} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6759} |
| `boundedLogPssKb` | {'int': 6759} |
| `boxNodeOtherPssKb` | {'int': 6759} |
| `cookiePersistPssKb` | {'int': 6759} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6759} |
| `execDaemonWindowProcesses` | {'int': 6759} |
| `execDaemonWindowPssKb` | {'int': 6759} |
| `kind` | {'str': 6759} |
| `playwrightServerPssKb` | {'int': 6759} |
| `playwrightWorkerPssKb` | {'int': 6759} |
| `sandHostPssKb` | {'int': 6759} |
| `sessionSyncPssKb` | {'int': 6759} |
| `supervisorPssKb` | {'int': 6759} |
| `uaGovernorPssKb` | {'int': 6759} |
| `unrecognizedNodeProcesses` | {'int': 6759} |
| `unrecognizedNodePssKb` | {'int': 6759} |
| `webBotAuthPssKb` | {'int': 6759} |
| `windowRouterPssKb` | {'int': 6759} |
| `xfcePanelPssKb` | {'int': 6759} |
| `xvfbPssKb` | {'int': 6759} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1490} |
| `kind` | {'str': 1490} |
| `source` | {'str': 1490} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6759 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
