# sandbox_telemetry_parse — 2026-12-21 14:30:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6630100 lines=14384
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6468 |
| `process_role_sample` | 6468 |
| `store_fuse_start` | 1436 |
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
| `chromeBrowserPssKb` | {'int': 6468} |
| `chromeGpuPssKb` | {'int': 6468} |
| `chromeOtherPssKb` | {'int': 6468} |
| `chromeProcesses` | {'int': 6468} |
| `chromeProfiles` | {'int': 6468} |
| `chromeRendererMaxPssKb` | {'int': 6468} |
| `chromeRendererPssKb` | {'int': 6468} |
| `chromeRenderers` | {'int': 6468} |
| `chromeTabs` | {'int': 6468} |
| `chromeTabsProbedProfiles` | {'int': 6468} |
| `chromeUtilityPssKb` | {'int': 6468} |
| `desktopPssKb` | {'int': 6468} |
| `hostPssKb` | {'int': 6468} |
| `kind` | {'str': 6468} |
| `memAvailableKb` | {'int': 6468} |
| `memTotalKb` | {'int': 6468} |
| `otherPssKb` | {'int': 6468} |
| `processes` | {'int': 6468} |
| `pssFallbackProcesses` | {'int': 6468} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6468} |
| `boundedLogPssKb` | {'int': 6468} |
| `boxNodeOtherPssKb` | {'int': 6468} |
| `cookiePersistPssKb` | {'int': 6468} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6468} |
| `execDaemonWindowProcesses` | {'int': 6468} |
| `execDaemonWindowPssKb` | {'int': 6468} |
| `kind` | {'str': 6468} |
| `playwrightServerPssKb` | {'int': 6468} |
| `playwrightWorkerPssKb` | {'int': 6468} |
| `sandHostPssKb` | {'int': 6468} |
| `sessionSyncPssKb` | {'int': 6468} |
| `supervisorPssKb` | {'int': 6468} |
| `uaGovernorPssKb` | {'int': 6468} |
| `unrecognizedNodeProcesses` | {'int': 6468} |
| `unrecognizedNodePssKb` | {'int': 6468} |
| `webBotAuthPssKb` | {'int': 6468} |
| `windowRouterPssKb` | {'int': 6468} |
| `xfcePanelPssKb` | {'int': 6468} |
| `xvfbPssKb` | {'int': 6468} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1436} |
| `kind` | {'str': 1436} |
| `source` | {'str': 1436} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6468 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
