# sandbox_telemetry_parse — 2026-12-23 01:31:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8081650 lines=17537
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7883 |
| `process_role_sample` | 7883 |
| `store_fuse_start` | 1759 |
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
| `chromeBrowserPssKb` | {'int': 7883} |
| `chromeGpuPssKb` | {'int': 7883} |
| `chromeOtherPssKb` | {'int': 7883} |
| `chromeProcesses` | {'int': 7883} |
| `chromeProfiles` | {'int': 7883} |
| `chromeRendererMaxPssKb` | {'int': 7883} |
| `chromeRendererPssKb` | {'int': 7883} |
| `chromeRenderers` | {'int': 7883} |
| `chromeTabs` | {'int': 7883} |
| `chromeTabsProbedProfiles` | {'int': 7883} |
| `chromeUtilityPssKb` | {'int': 7883} |
| `desktopPssKb` | {'int': 7883} |
| `hostPssKb` | {'int': 7883} |
| `kind` | {'str': 7883} |
| `memAvailableKb` | {'int': 7883} |
| `memTotalKb` | {'int': 7883} |
| `otherPssKb` | {'int': 7883} |
| `processes` | {'int': 7883} |
| `pssFallbackProcesses` | {'int': 7883} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7883} |
| `boundedLogPssKb` | {'int': 7883} |
| `boxNodeOtherPssKb` | {'int': 7883} |
| `cookiePersistPssKb` | {'int': 7883} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7883} |
| `execDaemonWindowProcesses` | {'int': 7883} |
| `execDaemonWindowPssKb` | {'int': 7883} |
| `kind` | {'str': 7883} |
| `playwrightServerPssKb` | {'int': 7883} |
| `playwrightWorkerPssKb` | {'int': 7883} |
| `sandHostPssKb` | {'int': 7883} |
| `sessionSyncPssKb` | {'int': 7883} |
| `supervisorPssKb` | {'int': 7883} |
| `uaGovernorPssKb` | {'int': 7883} |
| `unrecognizedNodeProcesses` | {'int': 7883} |
| `unrecognizedNodePssKb` | {'int': 7883} |
| `webBotAuthPssKb` | {'int': 7883} |
| `windowRouterPssKb` | {'int': 7883} |
| `xfcePanelPssKb` | {'int': 7883} |
| `xvfbPssKb` | {'int': 7883} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1759} |
| `kind` | {'str': 1759} |
| `source` | {'str': 1759} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7883 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
