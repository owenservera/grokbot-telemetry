# sandbox_telemetry_parse — 2026-12-19 00:04:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6273454 lines=13615
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6119 |
| `process_role_sample` | 6119 |
| `store_fuse_start` | 1367 |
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
| `chromeBrowserPssKb` | {'int': 6119} |
| `chromeGpuPssKb` | {'int': 6119} |
| `chromeOtherPssKb` | {'int': 6119} |
| `chromeProcesses` | {'int': 6119} |
| `chromeProfiles` | {'int': 6119} |
| `chromeRendererMaxPssKb` | {'int': 6119} |
| `chromeRendererPssKb` | {'int': 6119} |
| `chromeRenderers` | {'int': 6119} |
| `chromeTabs` | {'int': 6119} |
| `chromeTabsProbedProfiles` | {'int': 6119} |
| `chromeUtilityPssKb` | {'int': 6119} |
| `desktopPssKb` | {'int': 6119} |
| `hostPssKb` | {'int': 6119} |
| `kind` | {'str': 6119} |
| `memAvailableKb` | {'int': 6119} |
| `memTotalKb` | {'int': 6119} |
| `otherPssKb` | {'int': 6119} |
| `processes` | {'int': 6119} |
| `pssFallbackProcesses` | {'int': 6119} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6119} |
| `boundedLogPssKb` | {'int': 6119} |
| `boxNodeOtherPssKb` | {'int': 6119} |
| `cookiePersistPssKb` | {'int': 6119} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6119} |
| `execDaemonWindowProcesses` | {'int': 6119} |
| `execDaemonWindowPssKb` | {'int': 6119} |
| `kind` | {'str': 6119} |
| `playwrightServerPssKb` | {'int': 6119} |
| `playwrightWorkerPssKb` | {'int': 6119} |
| `sandHostPssKb` | {'int': 6119} |
| `sessionSyncPssKb` | {'int': 6119} |
| `supervisorPssKb` | {'int': 6119} |
| `uaGovernorPssKb` | {'int': 6119} |
| `unrecognizedNodeProcesses` | {'int': 6119} |
| `unrecognizedNodePssKb` | {'int': 6119} |
| `webBotAuthPssKb` | {'int': 6119} |
| `windowRouterPssKb` | {'int': 6119} |
| `xfcePanelPssKb` | {'int': 6119} |
| `xvfbPssKb` | {'int': 6119} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1367} |
| `kind` | {'str': 1367} |
| `source` | {'str': 1367} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6119 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
