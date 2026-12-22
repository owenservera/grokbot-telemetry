# sandbox_telemetry_parse — 2026-12-22 23:57:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8009815 lines=17383
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7813 |
| `process_role_sample` | 7813 |
| `store_fuse_start` | 1745 |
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
| `chromeBrowserPssKb` | {'int': 7813} |
| `chromeGpuPssKb` | {'int': 7813} |
| `chromeOtherPssKb` | {'int': 7813} |
| `chromeProcesses` | {'int': 7813} |
| `chromeProfiles` | {'int': 7813} |
| `chromeRendererMaxPssKb` | {'int': 7813} |
| `chromeRendererPssKb` | {'int': 7813} |
| `chromeRenderers` | {'int': 7813} |
| `chromeTabs` | {'int': 7813} |
| `chromeTabsProbedProfiles` | {'int': 7813} |
| `chromeUtilityPssKb` | {'int': 7813} |
| `desktopPssKb` | {'int': 7813} |
| `hostPssKb` | {'int': 7813} |
| `kind` | {'str': 7813} |
| `memAvailableKb` | {'int': 7813} |
| `memTotalKb` | {'int': 7813} |
| `otherPssKb` | {'int': 7813} |
| `processes` | {'int': 7813} |
| `pssFallbackProcesses` | {'int': 7813} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7813} |
| `boundedLogPssKb` | {'int': 7813} |
| `boxNodeOtherPssKb` | {'int': 7813} |
| `cookiePersistPssKb` | {'int': 7813} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7813} |
| `execDaemonWindowProcesses` | {'int': 7813} |
| `execDaemonWindowPssKb` | {'int': 7813} |
| `kind` | {'str': 7813} |
| `playwrightServerPssKb` | {'int': 7813} |
| `playwrightWorkerPssKb` | {'int': 7813} |
| `sandHostPssKb` | {'int': 7813} |
| `sessionSyncPssKb` | {'int': 7813} |
| `supervisorPssKb` | {'int': 7813} |
| `uaGovernorPssKb` | {'int': 7813} |
| `unrecognizedNodeProcesses` | {'int': 7813} |
| `unrecognizedNodePssKb` | {'int': 7813} |
| `webBotAuthPssKb` | {'int': 7813} |
| `windowRouterPssKb` | {'int': 7813} |
| `xfcePanelPssKb` | {'int': 7813} |
| `xvfbPssKb` | {'int': 7813} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1745} |
| `kind` | {'str': 1745} |
| `source` | {'str': 1745} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7813 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
