# sandbox_telemetry_parse — 2026-12-23 06:55:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8321066 lines=18042
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8117 |
| `process_role_sample` | 8117 |
| `store_fuse_start` | 1796 |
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
| `chromeBrowserPssKb` | {'int': 8117} |
| `chromeGpuPssKb` | {'int': 8117} |
| `chromeOtherPssKb` | {'int': 8117} |
| `chromeProcesses` | {'int': 8117} |
| `chromeProfiles` | {'int': 8117} |
| `chromeRendererMaxPssKb` | {'int': 8117} |
| `chromeRendererPssKb` | {'int': 8117} |
| `chromeRenderers` | {'int': 8117} |
| `chromeTabs` | {'int': 8117} |
| `chromeTabsProbedProfiles` | {'int': 8117} |
| `chromeUtilityPssKb` | {'int': 8117} |
| `desktopPssKb` | {'int': 8117} |
| `hostPssKb` | {'int': 8117} |
| `kind` | {'str': 8117} |
| `memAvailableKb` | {'int': 8117} |
| `memTotalKb` | {'int': 8117} |
| `otherPssKb` | {'int': 8117} |
| `processes` | {'int': 8117} |
| `pssFallbackProcesses` | {'int': 8117} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8117} |
| `boundedLogPssKb` | {'int': 8117} |
| `boxNodeOtherPssKb` | {'int': 8117} |
| `cookiePersistPssKb` | {'int': 8117} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8117} |
| `execDaemonWindowProcesses` | {'int': 8117} |
| `execDaemonWindowPssKb` | {'int': 8117} |
| `kind` | {'str': 8117} |
| `playwrightServerPssKb` | {'int': 8117} |
| `playwrightWorkerPssKb` | {'int': 8117} |
| `sandHostPssKb` | {'int': 8117} |
| `sessionSyncPssKb` | {'int': 8117} |
| `supervisorPssKb` | {'int': 8117} |
| `uaGovernorPssKb` | {'int': 8117} |
| `unrecognizedNodeProcesses` | {'int': 8117} |
| `unrecognizedNodePssKb` | {'int': 8117} |
| `webBotAuthPssKb` | {'int': 8117} |
| `windowRouterPssKb` | {'int': 8117} |
| `xfcePanelPssKb` | {'int': 8117} |
| `xvfbPssKb` | {'int': 8117} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1796} |
| `kind` | {'str': 1796} |
| `source` | {'str': 1796} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8117 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
