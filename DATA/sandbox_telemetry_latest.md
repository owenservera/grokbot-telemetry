# sandbox_telemetry_parse — 2026-12-19 01:30:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6335627 lines=13748
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6180 |
| `process_role_sample` | 6180 |
| `store_fuse_start` | 1378 |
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
| `chromeBrowserPssKb` | {'int': 6180} |
| `chromeGpuPssKb` | {'int': 6180} |
| `chromeOtherPssKb` | {'int': 6180} |
| `chromeProcesses` | {'int': 6180} |
| `chromeProfiles` | {'int': 6180} |
| `chromeRendererMaxPssKb` | {'int': 6180} |
| `chromeRendererPssKb` | {'int': 6180} |
| `chromeRenderers` | {'int': 6180} |
| `chromeTabs` | {'int': 6180} |
| `chromeTabsProbedProfiles` | {'int': 6180} |
| `chromeUtilityPssKb` | {'int': 6180} |
| `desktopPssKb` | {'int': 6180} |
| `hostPssKb` | {'int': 6180} |
| `kind` | {'str': 6180} |
| `memAvailableKb` | {'int': 6180} |
| `memTotalKb` | {'int': 6180} |
| `otherPssKb` | {'int': 6180} |
| `processes` | {'int': 6180} |
| `pssFallbackProcesses` | {'int': 6180} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6180} |
| `boundedLogPssKb` | {'int': 6180} |
| `boxNodeOtherPssKb` | {'int': 6180} |
| `cookiePersistPssKb` | {'int': 6180} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6180} |
| `execDaemonWindowProcesses` | {'int': 6180} |
| `execDaemonWindowPssKb` | {'int': 6180} |
| `kind` | {'str': 6180} |
| `playwrightServerPssKb` | {'int': 6180} |
| `playwrightWorkerPssKb` | {'int': 6180} |
| `sandHostPssKb` | {'int': 6180} |
| `sessionSyncPssKb` | {'int': 6180} |
| `supervisorPssKb` | {'int': 6180} |
| `uaGovernorPssKb` | {'int': 6180} |
| `unrecognizedNodeProcesses` | {'int': 6180} |
| `unrecognizedNodePssKb` | {'int': 6180} |
| `webBotAuthPssKb` | {'int': 6180} |
| `windowRouterPssKb` | {'int': 6180} |
| `xfcePanelPssKb` | {'int': 6180} |
| `xvfbPssKb` | {'int': 6180} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1378} |
| `kind` | {'str': 1378} |
| `source` | {'str': 1378} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6180 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
