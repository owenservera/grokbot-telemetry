# sandbox_telemetry_parse — 2026-12-22 01:47:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7119231 lines=15437
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6947 |
| `process_role_sample` | 6947 |
| `store_fuse_start` | 1531 |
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
| `chromeBrowserPssKb` | {'int': 6947} |
| `chromeGpuPssKb` | {'int': 6947} |
| `chromeOtherPssKb` | {'int': 6947} |
| `chromeProcesses` | {'int': 6947} |
| `chromeProfiles` | {'int': 6947} |
| `chromeRendererMaxPssKb` | {'int': 6947} |
| `chromeRendererPssKb` | {'int': 6947} |
| `chromeRenderers` | {'int': 6947} |
| `chromeTabs` | {'int': 6947} |
| `chromeTabsProbedProfiles` | {'int': 6947} |
| `chromeUtilityPssKb` | {'int': 6947} |
| `desktopPssKb` | {'int': 6947} |
| `hostPssKb` | {'int': 6947} |
| `kind` | {'str': 6947} |
| `memAvailableKb` | {'int': 6947} |
| `memTotalKb` | {'int': 6947} |
| `otherPssKb` | {'int': 6947} |
| `processes` | {'int': 6947} |
| `pssFallbackProcesses` | {'int': 6947} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6947} |
| `boundedLogPssKb` | {'int': 6947} |
| `boxNodeOtherPssKb` | {'int': 6947} |
| `cookiePersistPssKb` | {'int': 6947} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6947} |
| `execDaemonWindowProcesses` | {'int': 6947} |
| `execDaemonWindowPssKb` | {'int': 6947} |
| `kind` | {'str': 6947} |
| `playwrightServerPssKb` | {'int': 6947} |
| `playwrightWorkerPssKb` | {'int': 6947} |
| `sandHostPssKb` | {'int': 6947} |
| `sessionSyncPssKb` | {'int': 6947} |
| `supervisorPssKb` | {'int': 6947} |
| `uaGovernorPssKb` | {'int': 6947} |
| `unrecognizedNodeProcesses` | {'int': 6947} |
| `unrecognizedNodePssKb` | {'int': 6947} |
| `webBotAuthPssKb` | {'int': 6947} |
| `windowRouterPssKb` | {'int': 6947} |
| `xfcePanelPssKb` | {'int': 6947} |
| `xvfbPssKb` | {'int': 6947} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1531} |
| `kind` | {'str': 1531} |
| `source` | {'str': 1531} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6947 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
