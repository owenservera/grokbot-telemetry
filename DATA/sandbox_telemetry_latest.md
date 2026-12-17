# sandbox_telemetry_parse — 2026-12-17 12:15:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4729030 lines=10271
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4611 |
| `process_role_sample` | 4611 |
| `store_fuse_start` | 1039 |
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
| `chromeBrowserPssKb` | {'int': 4611} |
| `chromeGpuPssKb` | {'int': 4611} |
| `chromeOtherPssKb` | {'int': 4611} |
| `chromeProcesses` | {'int': 4611} |
| `chromeProfiles` | {'int': 4611} |
| `chromeRendererMaxPssKb` | {'int': 4611} |
| `chromeRendererPssKb` | {'int': 4611} |
| `chromeRenderers` | {'int': 4611} |
| `chromeTabs` | {'int': 4611} |
| `chromeTabsProbedProfiles` | {'int': 4611} |
| `chromeUtilityPssKb` | {'int': 4611} |
| `desktopPssKb` | {'int': 4611} |
| `hostPssKb` | {'int': 4611} |
| `kind` | {'str': 4611} |
| `memAvailableKb` | {'int': 4611} |
| `memTotalKb` | {'int': 4611} |
| `otherPssKb` | {'int': 4611} |
| `processes` | {'int': 4611} |
| `pssFallbackProcesses` | {'int': 4611} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4611} |
| `boundedLogPssKb` | {'int': 4611} |
| `boxNodeOtherPssKb` | {'int': 4611} |
| `cookiePersistPssKb` | {'int': 4611} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4611} |
| `execDaemonWindowProcesses` | {'int': 4611} |
| `execDaemonWindowPssKb` | {'int': 4611} |
| `kind` | {'str': 4611} |
| `playwrightServerPssKb` | {'int': 4611} |
| `playwrightWorkerPssKb` | {'int': 4611} |
| `sandHostPssKb` | {'int': 4611} |
| `sessionSyncPssKb` | {'int': 4611} |
| `supervisorPssKb` | {'int': 4611} |
| `uaGovernorPssKb` | {'int': 4611} |
| `unrecognizedNodeProcesses` | {'int': 4611} |
| `unrecognizedNodePssKb` | {'int': 4611} |
| `webBotAuthPssKb` | {'int': 4611} |
| `windowRouterPssKb` | {'int': 4611} |
| `xfcePanelPssKb` | {'int': 4611} |
| `xvfbPssKb` | {'int': 4611} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1039} |
| `kind` | {'str': 1039} |
| `source` | {'str': 1039} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4611 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
