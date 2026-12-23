# sandbox_telemetry_parse — 2026-12-23 07:49:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8368043 lines=18140
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8163 |
| `process_role_sample` | 8163 |
| `store_fuse_start` | 1802 |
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
| `chromeBrowserPssKb` | {'int': 8163} |
| `chromeGpuPssKb` | {'int': 8163} |
| `chromeOtherPssKb` | {'int': 8163} |
| `chromeProcesses` | {'int': 8163} |
| `chromeProfiles` | {'int': 8163} |
| `chromeRendererMaxPssKb` | {'int': 8163} |
| `chromeRendererPssKb` | {'int': 8163} |
| `chromeRenderers` | {'int': 8163} |
| `chromeTabs` | {'int': 8163} |
| `chromeTabsProbedProfiles` | {'int': 8163} |
| `chromeUtilityPssKb` | {'int': 8163} |
| `desktopPssKb` | {'int': 8163} |
| `hostPssKb` | {'int': 8163} |
| `kind` | {'str': 8163} |
| `memAvailableKb` | {'int': 8163} |
| `memTotalKb` | {'int': 8163} |
| `otherPssKb` | {'int': 8163} |
| `processes` | {'int': 8163} |
| `pssFallbackProcesses` | {'int': 8163} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8163} |
| `boundedLogPssKb` | {'int': 8163} |
| `boxNodeOtherPssKb` | {'int': 8163} |
| `cookiePersistPssKb` | {'int': 8163} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8163} |
| `execDaemonWindowProcesses` | {'int': 8163} |
| `execDaemonWindowPssKb` | {'int': 8163} |
| `kind` | {'str': 8163} |
| `playwrightServerPssKb` | {'int': 8163} |
| `playwrightWorkerPssKb` | {'int': 8163} |
| `sandHostPssKb` | {'int': 8163} |
| `sessionSyncPssKb` | {'int': 8163} |
| `supervisorPssKb` | {'int': 8163} |
| `uaGovernorPssKb` | {'int': 8163} |
| `unrecognizedNodeProcesses` | {'int': 8163} |
| `unrecognizedNodePssKb` | {'int': 8163} |
| `webBotAuthPssKb` | {'int': 8163} |
| `windowRouterPssKb` | {'int': 8163} |
| `xfcePanelPssKb` | {'int': 8163} |
| `xvfbPssKb` | {'int': 8163} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1802} |
| `kind` | {'str': 1802} |
| `source` | {'str': 1802} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8163 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
