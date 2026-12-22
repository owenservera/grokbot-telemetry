# sandbox_telemetry_parse — 2026-12-22 23:27:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7992182 lines=17343
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7796 |
| `process_role_sample` | 7796 |
| `store_fuse_start` | 1739 |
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
| `chromeBrowserPssKb` | {'int': 7796} |
| `chromeGpuPssKb` | {'int': 7796} |
| `chromeOtherPssKb` | {'int': 7796} |
| `chromeProcesses` | {'int': 7796} |
| `chromeProfiles` | {'int': 7796} |
| `chromeRendererMaxPssKb` | {'int': 7796} |
| `chromeRendererPssKb` | {'int': 7796} |
| `chromeRenderers` | {'int': 7796} |
| `chromeTabs` | {'int': 7796} |
| `chromeTabsProbedProfiles` | {'int': 7796} |
| `chromeUtilityPssKb` | {'int': 7796} |
| `desktopPssKb` | {'int': 7796} |
| `hostPssKb` | {'int': 7796} |
| `kind` | {'str': 7796} |
| `memAvailableKb` | {'int': 7796} |
| `memTotalKb` | {'int': 7796} |
| `otherPssKb` | {'int': 7796} |
| `processes` | {'int': 7796} |
| `pssFallbackProcesses` | {'int': 7796} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7796} |
| `boundedLogPssKb` | {'int': 7796} |
| `boxNodeOtherPssKb` | {'int': 7796} |
| `cookiePersistPssKb` | {'int': 7796} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7796} |
| `execDaemonWindowProcesses` | {'int': 7796} |
| `execDaemonWindowPssKb` | {'int': 7796} |
| `kind` | {'str': 7796} |
| `playwrightServerPssKb` | {'int': 7796} |
| `playwrightWorkerPssKb` | {'int': 7796} |
| `sandHostPssKb` | {'int': 7796} |
| `sessionSyncPssKb` | {'int': 7796} |
| `supervisorPssKb` | {'int': 7796} |
| `uaGovernorPssKb` | {'int': 7796} |
| `unrecognizedNodeProcesses` | {'int': 7796} |
| `unrecognizedNodePssKb` | {'int': 7796} |
| `webBotAuthPssKb` | {'int': 7796} |
| `windowRouterPssKb` | {'int': 7796} |
| `xfcePanelPssKb` | {'int': 7796} |
| `xvfbPssKb` | {'int': 7796} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1739} |
| `kind` | {'str': 1739} |
| `source` | {'str': 1739} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7796 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
