# sandbox_telemetry_parse — 2026-12-21 14:48:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6639424 lines=14405
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6477 |
| `process_role_sample` | 6477 |
| `store_fuse_start` | 1439 |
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
| `chromeBrowserPssKb` | {'int': 6477} |
| `chromeGpuPssKb` | {'int': 6477} |
| `chromeOtherPssKb` | {'int': 6477} |
| `chromeProcesses` | {'int': 6477} |
| `chromeProfiles` | {'int': 6477} |
| `chromeRendererMaxPssKb` | {'int': 6477} |
| `chromeRendererPssKb` | {'int': 6477} |
| `chromeRenderers` | {'int': 6477} |
| `chromeTabs` | {'int': 6477} |
| `chromeTabsProbedProfiles` | {'int': 6477} |
| `chromeUtilityPssKb` | {'int': 6477} |
| `desktopPssKb` | {'int': 6477} |
| `hostPssKb` | {'int': 6477} |
| `kind` | {'str': 6477} |
| `memAvailableKb` | {'int': 6477} |
| `memTotalKb` | {'int': 6477} |
| `otherPssKb` | {'int': 6477} |
| `processes` | {'int': 6477} |
| `pssFallbackProcesses` | {'int': 6477} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6477} |
| `boundedLogPssKb` | {'int': 6477} |
| `boxNodeOtherPssKb` | {'int': 6477} |
| `cookiePersistPssKb` | {'int': 6477} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6477} |
| `execDaemonWindowProcesses` | {'int': 6477} |
| `execDaemonWindowPssKb` | {'int': 6477} |
| `kind` | {'str': 6477} |
| `playwrightServerPssKb` | {'int': 6477} |
| `playwrightWorkerPssKb` | {'int': 6477} |
| `sandHostPssKb` | {'int': 6477} |
| `sessionSyncPssKb` | {'int': 6477} |
| `supervisorPssKb` | {'int': 6477} |
| `uaGovernorPssKb` | {'int': 6477} |
| `unrecognizedNodeProcesses` | {'int': 6477} |
| `unrecognizedNodePssKb` | {'int': 6477} |
| `webBotAuthPssKb` | {'int': 6477} |
| `windowRouterPssKb` | {'int': 6477} |
| `xfcePanelPssKb` | {'int': 6477} |
| `xvfbPssKb` | {'int': 6477} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1439} |
| `kind` | {'str': 1439} |
| `source` | {'str': 1439} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6477 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
