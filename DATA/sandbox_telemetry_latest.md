# sandbox_telemetry_parse — 2026-12-17 06:43:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4464784 lines=9710
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4353 |
| `process_role_sample` | 4353 |
| `store_fuse_start` | 994 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4353} |
| `chromeGpuPssKb` | {'int': 4353} |
| `chromeOtherPssKb` | {'int': 4353} |
| `chromeProcesses` | {'int': 4353} |
| `chromeProfiles` | {'int': 4353} |
| `chromeRendererMaxPssKb` | {'int': 4353} |
| `chromeRendererPssKb` | {'int': 4353} |
| `chromeRenderers` | {'int': 4353} |
| `chromeTabs` | {'int': 4353} |
| `chromeTabsProbedProfiles` | {'int': 4353} |
| `chromeUtilityPssKb` | {'int': 4353} |
| `desktopPssKb` | {'int': 4353} |
| `hostPssKb` | {'int': 4353} |
| `kind` | {'str': 4353} |
| `memAvailableKb` | {'int': 4353} |
| `memTotalKb` | {'int': 4353} |
| `otherPssKb` | {'int': 4353} |
| `processes` | {'int': 4353} |
| `pssFallbackProcesses` | {'int': 4353} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4353} |
| `boundedLogPssKb` | {'int': 4353} |
| `boxNodeOtherPssKb` | {'int': 4353} |
| `cookiePersistPssKb` | {'int': 4353} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4353} |
| `execDaemonWindowProcesses` | {'int': 4353} |
| `execDaemonWindowPssKb` | {'int': 4353} |
| `kind` | {'str': 4353} |
| `playwrightServerPssKb` | {'int': 4353} |
| `playwrightWorkerPssKb` | {'int': 4353} |
| `sandHostPssKb` | {'int': 4353} |
| `sessionSyncPssKb` | {'int': 4353} |
| `supervisorPssKb` | {'int': 4353} |
| `uaGovernorPssKb` | {'int': 4353} |
| `unrecognizedNodeProcesses` | {'int': 4353} |
| `unrecognizedNodePssKb` | {'int': 4353} |
| `webBotAuthPssKb` | {'int': 4353} |
| `windowRouterPssKb` | {'int': 4353} |
| `xfcePanelPssKb` | {'int': 4353} |
| `xvfbPssKb` | {'int': 4353} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 994} |
| `kind` | {'str': 994} |
| `source` | {'str': 994} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4353 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
