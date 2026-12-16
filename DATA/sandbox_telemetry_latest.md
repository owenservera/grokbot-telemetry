# sandbox_telemetry_parse — 2026-12-16 02:57:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3215391 lines=7039
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3135 |
| `process_role_sample` | 3135 |
| `store_fuse_start` | 759 |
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
| `chromeBrowserPssKb` | {'int': 3135} |
| `chromeGpuPssKb` | {'int': 3135} |
| `chromeOtherPssKb` | {'int': 3135} |
| `chromeProcesses` | {'int': 3135} |
| `chromeProfiles` | {'int': 3135} |
| `chromeRendererMaxPssKb` | {'int': 3135} |
| `chromeRendererPssKb` | {'int': 3135} |
| `chromeRenderers` | {'int': 3135} |
| `chromeTabs` | {'int': 3135} |
| `chromeTabsProbedProfiles` | {'int': 3135} |
| `chromeUtilityPssKb` | {'int': 3135} |
| `desktopPssKb` | {'int': 3135} |
| `hostPssKb` | {'int': 3135} |
| `kind` | {'str': 3135} |
| `memAvailableKb` | {'int': 3135} |
| `memTotalKb` | {'int': 3135} |
| `otherPssKb` | {'int': 3135} |
| `processes` | {'int': 3135} |
| `pssFallbackProcesses` | {'int': 3135} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3135} |
| `boundedLogPssKb` | {'int': 3135} |
| `boxNodeOtherPssKb` | {'int': 3135} |
| `cookiePersistPssKb` | {'int': 3135} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3135} |
| `execDaemonWindowProcesses` | {'int': 3135} |
| `execDaemonWindowPssKb` | {'int': 3135} |
| `kind` | {'str': 3135} |
| `playwrightServerPssKb` | {'int': 3135} |
| `playwrightWorkerPssKb` | {'int': 3135} |
| `sandHostPssKb` | {'int': 3135} |
| `sessionSyncPssKb` | {'int': 3135} |
| `supervisorPssKb` | {'int': 3135} |
| `uaGovernorPssKb` | {'int': 3135} |
| `unrecognizedNodeProcesses` | {'int': 3135} |
| `unrecognizedNodePssKb` | {'int': 3135} |
| `webBotAuthPssKb` | {'int': 3135} |
| `windowRouterPssKb` | {'int': 3135} |
| `xfcePanelPssKb` | {'int': 3135} |
| `xvfbPssKb` | {'int': 3135} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 759} |
| `kind` | {'str': 759} |
| `source` | {'str': 759} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3135 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
