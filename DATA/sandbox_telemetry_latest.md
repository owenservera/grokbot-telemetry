# sandbox_telemetry_parse — 2026-12-22 10:49:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7488555 lines=16243
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7307 |
| `process_role_sample` | 7307 |
| `store_fuse_start` | 1617 |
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
| `chromeBrowserPssKb` | {'int': 7307} |
| `chromeGpuPssKb` | {'int': 7307} |
| `chromeOtherPssKb` | {'int': 7307} |
| `chromeProcesses` | {'int': 7307} |
| `chromeProfiles` | {'int': 7307} |
| `chromeRendererMaxPssKb` | {'int': 7307} |
| `chromeRendererPssKb` | {'int': 7307} |
| `chromeRenderers` | {'int': 7307} |
| `chromeTabs` | {'int': 7307} |
| `chromeTabsProbedProfiles` | {'int': 7307} |
| `chromeUtilityPssKb` | {'int': 7307} |
| `desktopPssKb` | {'int': 7307} |
| `hostPssKb` | {'int': 7307} |
| `kind` | {'str': 7307} |
| `memAvailableKb` | {'int': 7307} |
| `memTotalKb` | {'int': 7307} |
| `otherPssKb` | {'int': 7307} |
| `processes` | {'int': 7307} |
| `pssFallbackProcesses` | {'int': 7307} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7307} |
| `boundedLogPssKb` | {'int': 7307} |
| `boxNodeOtherPssKb` | {'int': 7307} |
| `cookiePersistPssKb` | {'int': 7307} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7307} |
| `execDaemonWindowProcesses` | {'int': 7307} |
| `execDaemonWindowPssKb` | {'int': 7307} |
| `kind` | {'str': 7307} |
| `playwrightServerPssKb` | {'int': 7307} |
| `playwrightWorkerPssKb` | {'int': 7307} |
| `sandHostPssKb` | {'int': 7307} |
| `sessionSyncPssKb` | {'int': 7307} |
| `supervisorPssKb` | {'int': 7307} |
| `uaGovernorPssKb` | {'int': 7307} |
| `unrecognizedNodeProcesses` | {'int': 7307} |
| `unrecognizedNodePssKb` | {'int': 7307} |
| `webBotAuthPssKb` | {'int': 7307} |
| `windowRouterPssKb` | {'int': 7307} |
| `xfcePanelPssKb` | {'int': 7307} |
| `xvfbPssKb` | {'int': 7307} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1617} |
| `kind` | {'str': 1617} |
| `source` | {'str': 1617} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7307 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
