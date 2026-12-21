# sandbox_telemetry_parse — 2026-12-21 22:04:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6956701 lines=15084
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6788 |
| `process_role_sample` | 6788 |
| `store_fuse_start` | 1496 |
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
| `chromeBrowserPssKb` | {'int': 6788} |
| `chromeGpuPssKb` | {'int': 6788} |
| `chromeOtherPssKb` | {'int': 6788} |
| `chromeProcesses` | {'int': 6788} |
| `chromeProfiles` | {'int': 6788} |
| `chromeRendererMaxPssKb` | {'int': 6788} |
| `chromeRendererPssKb` | {'int': 6788} |
| `chromeRenderers` | {'int': 6788} |
| `chromeTabs` | {'int': 6788} |
| `chromeTabsProbedProfiles` | {'int': 6788} |
| `chromeUtilityPssKb` | {'int': 6788} |
| `desktopPssKb` | {'int': 6788} |
| `hostPssKb` | {'int': 6788} |
| `kind` | {'str': 6788} |
| `memAvailableKb` | {'int': 6788} |
| `memTotalKb` | {'int': 6788} |
| `otherPssKb` | {'int': 6788} |
| `processes` | {'int': 6788} |
| `pssFallbackProcesses` | {'int': 6788} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6788} |
| `boundedLogPssKb` | {'int': 6788} |
| `boxNodeOtherPssKb` | {'int': 6788} |
| `cookiePersistPssKb` | {'int': 6788} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6788} |
| `execDaemonWindowProcesses` | {'int': 6788} |
| `execDaemonWindowPssKb` | {'int': 6788} |
| `kind` | {'str': 6788} |
| `playwrightServerPssKb` | {'int': 6788} |
| `playwrightWorkerPssKb` | {'int': 6788} |
| `sandHostPssKb` | {'int': 6788} |
| `sessionSyncPssKb` | {'int': 6788} |
| `supervisorPssKb` | {'int': 6788} |
| `uaGovernorPssKb` | {'int': 6788} |
| `unrecognizedNodeProcesses` | {'int': 6788} |
| `unrecognizedNodePssKb` | {'int': 6788} |
| `webBotAuthPssKb` | {'int': 6788} |
| `windowRouterPssKb` | {'int': 6788} |
| `xfcePanelPssKb` | {'int': 6788} |
| `xvfbPssKb` | {'int': 6788} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1496} |
| `kind` | {'str': 1496} |
| `source` | {'str': 1496} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6788 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
