# sandbox_telemetry_parse — 2026-12-18 07:43:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5590928 lines=12128
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5452 |
| `process_role_sample` | 5452 |
| `store_fuse_start` | 1214 |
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
| `chromeBrowserPssKb` | {'int': 5452} |
| `chromeGpuPssKb` | {'int': 5452} |
| `chromeOtherPssKb` | {'int': 5452} |
| `chromeProcesses` | {'int': 5452} |
| `chromeProfiles` | {'int': 5452} |
| `chromeRendererMaxPssKb` | {'int': 5452} |
| `chromeRendererPssKb` | {'int': 5452} |
| `chromeRenderers` | {'int': 5452} |
| `chromeTabs` | {'int': 5452} |
| `chromeTabsProbedProfiles` | {'int': 5452} |
| `chromeUtilityPssKb` | {'int': 5452} |
| `desktopPssKb` | {'int': 5452} |
| `hostPssKb` | {'int': 5452} |
| `kind` | {'str': 5452} |
| `memAvailableKb` | {'int': 5452} |
| `memTotalKb` | {'int': 5452} |
| `otherPssKb` | {'int': 5452} |
| `processes` | {'int': 5452} |
| `pssFallbackProcesses` | {'int': 5452} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5452} |
| `boundedLogPssKb` | {'int': 5452} |
| `boxNodeOtherPssKb` | {'int': 5452} |
| `cookiePersistPssKb` | {'int': 5452} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5452} |
| `execDaemonWindowProcesses` | {'int': 5452} |
| `execDaemonWindowPssKb` | {'int': 5452} |
| `kind` | {'str': 5452} |
| `playwrightServerPssKb` | {'int': 5452} |
| `playwrightWorkerPssKb` | {'int': 5452} |
| `sandHostPssKb` | {'int': 5452} |
| `sessionSyncPssKb` | {'int': 5452} |
| `supervisorPssKb` | {'int': 5452} |
| `uaGovernorPssKb` | {'int': 5452} |
| `unrecognizedNodeProcesses` | {'int': 5452} |
| `unrecognizedNodePssKb` | {'int': 5452} |
| `webBotAuthPssKb` | {'int': 5452} |
| `windowRouterPssKb` | {'int': 5452} |
| `xfcePanelPssKb` | {'int': 5452} |
| `xvfbPssKb` | {'int': 5452} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1214} |
| `kind` | {'str': 1214} |
| `source` | {'str': 1214} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5452 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
