# sandbox_telemetry_parse — 2026-12-21 22:32:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6982072 lines=15137
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6813 |
| `process_role_sample` | 6813 |
| `store_fuse_start` | 1499 |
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
| `chromeBrowserPssKb` | {'int': 6813} |
| `chromeGpuPssKb` | {'int': 6813} |
| `chromeOtherPssKb` | {'int': 6813} |
| `chromeProcesses` | {'int': 6813} |
| `chromeProfiles` | {'int': 6813} |
| `chromeRendererMaxPssKb` | {'int': 6813} |
| `chromeRendererPssKb` | {'int': 6813} |
| `chromeRenderers` | {'int': 6813} |
| `chromeTabs` | {'int': 6813} |
| `chromeTabsProbedProfiles` | {'int': 6813} |
| `chromeUtilityPssKb` | {'int': 6813} |
| `desktopPssKb` | {'int': 6813} |
| `hostPssKb` | {'int': 6813} |
| `kind` | {'str': 6813} |
| `memAvailableKb` | {'int': 6813} |
| `memTotalKb` | {'int': 6813} |
| `otherPssKb` | {'int': 6813} |
| `processes` | {'int': 6813} |
| `pssFallbackProcesses` | {'int': 6813} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6813} |
| `boundedLogPssKb` | {'int': 6813} |
| `boxNodeOtherPssKb` | {'int': 6813} |
| `cookiePersistPssKb` | {'int': 6813} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6813} |
| `execDaemonWindowProcesses` | {'int': 6813} |
| `execDaemonWindowPssKb` | {'int': 6813} |
| `kind` | {'str': 6813} |
| `playwrightServerPssKb` | {'int': 6813} |
| `playwrightWorkerPssKb` | {'int': 6813} |
| `sandHostPssKb` | {'int': 6813} |
| `sessionSyncPssKb` | {'int': 6813} |
| `supervisorPssKb` | {'int': 6813} |
| `uaGovernorPssKb` | {'int': 6813} |
| `unrecognizedNodeProcesses` | {'int': 6813} |
| `unrecognizedNodePssKb` | {'int': 6813} |
| `webBotAuthPssKb` | {'int': 6813} |
| `windowRouterPssKb` | {'int': 6813} |
| `xfcePanelPssKb` | {'int': 6813} |
| `xvfbPssKb` | {'int': 6813} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1499} |
| `kind` | {'str': 1499} |
| `source` | {'str': 1499} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6813 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
