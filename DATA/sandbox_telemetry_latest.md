# sandbox_telemetry_parse — 2026-12-22 15:09:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7660412 lines=16617
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7474 |
| `process_role_sample` | 7474 |
| `store_fuse_start` | 1657 |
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
| `chromeBrowserPssKb` | {'int': 7474} |
| `chromeGpuPssKb` | {'int': 7474} |
| `chromeOtherPssKb` | {'int': 7474} |
| `chromeProcesses` | {'int': 7474} |
| `chromeProfiles` | {'int': 7474} |
| `chromeRendererMaxPssKb` | {'int': 7474} |
| `chromeRendererPssKb` | {'int': 7474} |
| `chromeRenderers` | {'int': 7474} |
| `chromeTabs` | {'int': 7474} |
| `chromeTabsProbedProfiles` | {'int': 7474} |
| `chromeUtilityPssKb` | {'int': 7474} |
| `desktopPssKb` | {'int': 7474} |
| `hostPssKb` | {'int': 7474} |
| `kind` | {'str': 7474} |
| `memAvailableKb` | {'int': 7474} |
| `memTotalKb` | {'int': 7474} |
| `otherPssKb` | {'int': 7474} |
| `processes` | {'int': 7474} |
| `pssFallbackProcesses` | {'int': 7474} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7474} |
| `boundedLogPssKb` | {'int': 7474} |
| `boxNodeOtherPssKb` | {'int': 7474} |
| `cookiePersistPssKb` | {'int': 7474} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7474} |
| `execDaemonWindowProcesses` | {'int': 7474} |
| `execDaemonWindowPssKb` | {'int': 7474} |
| `kind` | {'str': 7474} |
| `playwrightServerPssKb` | {'int': 7474} |
| `playwrightWorkerPssKb` | {'int': 7474} |
| `sandHostPssKb` | {'int': 7474} |
| `sessionSyncPssKb` | {'int': 7474} |
| `supervisorPssKb` | {'int': 7474} |
| `uaGovernorPssKb` | {'int': 7474} |
| `unrecognizedNodeProcesses` | {'int': 7474} |
| `unrecognizedNodePssKb` | {'int': 7474} |
| `webBotAuthPssKb` | {'int': 7474} |
| `windowRouterPssKb` | {'int': 7474} |
| `xfcePanelPssKb` | {'int': 7474} |
| `xvfbPssKb` | {'int': 7474} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1657} |
| `kind` | {'str': 1657} |
| `source` | {'str': 1657} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7474 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
