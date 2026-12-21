# sandbox_telemetry_parse — 2026-12-21 14:25:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6624894 lines=14372
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6463 |
| `process_role_sample` | 6463 |
| `store_fuse_start` | 1434 |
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
| `chromeBrowserPssKb` | {'int': 6463} |
| `chromeGpuPssKb` | {'int': 6463} |
| `chromeOtherPssKb` | {'int': 6463} |
| `chromeProcesses` | {'int': 6463} |
| `chromeProfiles` | {'int': 6463} |
| `chromeRendererMaxPssKb` | {'int': 6463} |
| `chromeRendererPssKb` | {'int': 6463} |
| `chromeRenderers` | {'int': 6463} |
| `chromeTabs` | {'int': 6463} |
| `chromeTabsProbedProfiles` | {'int': 6463} |
| `chromeUtilityPssKb` | {'int': 6463} |
| `desktopPssKb` | {'int': 6463} |
| `hostPssKb` | {'int': 6463} |
| `kind` | {'str': 6463} |
| `memAvailableKb` | {'int': 6463} |
| `memTotalKb` | {'int': 6463} |
| `otherPssKb` | {'int': 6463} |
| `processes` | {'int': 6463} |
| `pssFallbackProcesses` | {'int': 6463} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6463} |
| `boundedLogPssKb` | {'int': 6463} |
| `boxNodeOtherPssKb` | {'int': 6463} |
| `cookiePersistPssKb` | {'int': 6463} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6463} |
| `execDaemonWindowProcesses` | {'int': 6463} |
| `execDaemonWindowPssKb` | {'int': 6463} |
| `kind` | {'str': 6463} |
| `playwrightServerPssKb` | {'int': 6463} |
| `playwrightWorkerPssKb` | {'int': 6463} |
| `sandHostPssKb` | {'int': 6463} |
| `sessionSyncPssKb` | {'int': 6463} |
| `supervisorPssKb` | {'int': 6463} |
| `uaGovernorPssKb` | {'int': 6463} |
| `unrecognizedNodeProcesses` | {'int': 6463} |
| `unrecognizedNodePssKb` | {'int': 6463} |
| `webBotAuthPssKb` | {'int': 6463} |
| `windowRouterPssKb` | {'int': 6463} |
| `xfcePanelPssKb` | {'int': 6463} |
| `xvfbPssKb` | {'int': 6463} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1434} |
| `kind` | {'str': 1434} |
| `source` | {'str': 1434} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6463 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
