# sandbox_telemetry_parse — 2026-12-23 04:57:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8224247 lines=17842
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8022 |
| `process_role_sample` | 8022 |
| `store_fuse_start` | 1786 |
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
| `chromeBrowserPssKb` | {'int': 8022} |
| `chromeGpuPssKb` | {'int': 8022} |
| `chromeOtherPssKb` | {'int': 8022} |
| `chromeProcesses` | {'int': 8022} |
| `chromeProfiles` | {'int': 8022} |
| `chromeRendererMaxPssKb` | {'int': 8022} |
| `chromeRendererPssKb` | {'int': 8022} |
| `chromeRenderers` | {'int': 8022} |
| `chromeTabs` | {'int': 8022} |
| `chromeTabsProbedProfiles` | {'int': 8022} |
| `chromeUtilityPssKb` | {'int': 8022} |
| `desktopPssKb` | {'int': 8022} |
| `hostPssKb` | {'int': 8022} |
| `kind` | {'str': 8022} |
| `memAvailableKb` | {'int': 8022} |
| `memTotalKb` | {'int': 8022} |
| `otherPssKb` | {'int': 8022} |
| `processes` | {'int': 8022} |
| `pssFallbackProcesses` | {'int': 8022} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8022} |
| `boundedLogPssKb` | {'int': 8022} |
| `boxNodeOtherPssKb` | {'int': 8022} |
| `cookiePersistPssKb` | {'int': 8022} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8022} |
| `execDaemonWindowProcesses` | {'int': 8022} |
| `execDaemonWindowPssKb` | {'int': 8022} |
| `kind` | {'str': 8022} |
| `playwrightServerPssKb` | {'int': 8022} |
| `playwrightWorkerPssKb` | {'int': 8022} |
| `sandHostPssKb` | {'int': 8022} |
| `sessionSyncPssKb` | {'int': 8022} |
| `supervisorPssKb` | {'int': 8022} |
| `uaGovernorPssKb` | {'int': 8022} |
| `unrecognizedNodeProcesses` | {'int': 8022} |
| `unrecognizedNodePssKb` | {'int': 8022} |
| `webBotAuthPssKb` | {'int': 8022} |
| `windowRouterPssKb` | {'int': 8022} |
| `xfcePanelPssKb` | {'int': 8022} |
| `xvfbPssKb` | {'int': 8022} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1786} |
| `kind` | {'str': 1786} |
| `source` | {'str': 1786} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8022 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
