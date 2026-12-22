# sandbox_telemetry_parse — 2026-12-22 15:48:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7690185 lines=16681
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7503 |
| `process_role_sample` | 7503 |
| `store_fuse_start` | 1663 |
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
| `chromeBrowserPssKb` | {'int': 7503} |
| `chromeGpuPssKb` | {'int': 7503} |
| `chromeOtherPssKb` | {'int': 7503} |
| `chromeProcesses` | {'int': 7503} |
| `chromeProfiles` | {'int': 7503} |
| `chromeRendererMaxPssKb` | {'int': 7503} |
| `chromeRendererPssKb` | {'int': 7503} |
| `chromeRenderers` | {'int': 7503} |
| `chromeTabs` | {'int': 7503} |
| `chromeTabsProbedProfiles` | {'int': 7503} |
| `chromeUtilityPssKb` | {'int': 7503} |
| `desktopPssKb` | {'int': 7503} |
| `hostPssKb` | {'int': 7503} |
| `kind` | {'str': 7503} |
| `memAvailableKb` | {'int': 7503} |
| `memTotalKb` | {'int': 7503} |
| `otherPssKb` | {'int': 7503} |
| `processes` | {'int': 7503} |
| `pssFallbackProcesses` | {'int': 7503} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7503} |
| `boundedLogPssKb` | {'int': 7503} |
| `boxNodeOtherPssKb` | {'int': 7503} |
| `cookiePersistPssKb` | {'int': 7503} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7503} |
| `execDaemonWindowProcesses` | {'int': 7503} |
| `execDaemonWindowPssKb` | {'int': 7503} |
| `kind` | {'str': 7503} |
| `playwrightServerPssKb` | {'int': 7503} |
| `playwrightWorkerPssKb` | {'int': 7503} |
| `sandHostPssKb` | {'int': 7503} |
| `sessionSyncPssKb` | {'int': 7503} |
| `supervisorPssKb` | {'int': 7503} |
| `uaGovernorPssKb` | {'int': 7503} |
| `unrecognizedNodeProcesses` | {'int': 7503} |
| `unrecognizedNodePssKb` | {'int': 7503} |
| `webBotAuthPssKb` | {'int': 7503} |
| `windowRouterPssKb` | {'int': 7503} |
| `xfcePanelPssKb` | {'int': 7503} |
| `xvfbPssKb` | {'int': 7503} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1663} |
| `kind` | {'str': 1663} |
| `source` | {'str': 1663} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7503 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
