# sandbox_telemetry_parse — 2026-12-16 15:57:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3783857 lines=8256
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3689 |
| `process_role_sample` | 3689 |
| `store_fuse_start` | 868 |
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
| `chromeBrowserPssKb` | {'int': 3689} |
| `chromeGpuPssKb` | {'int': 3689} |
| `chromeOtherPssKb` | {'int': 3689} |
| `chromeProcesses` | {'int': 3689} |
| `chromeProfiles` | {'int': 3689} |
| `chromeRendererMaxPssKb` | {'int': 3689} |
| `chromeRendererPssKb` | {'int': 3689} |
| `chromeRenderers` | {'int': 3689} |
| `chromeTabs` | {'int': 3689} |
| `chromeTabsProbedProfiles` | {'int': 3689} |
| `chromeUtilityPssKb` | {'int': 3689} |
| `desktopPssKb` | {'int': 3689} |
| `hostPssKb` | {'int': 3689} |
| `kind` | {'str': 3689} |
| `memAvailableKb` | {'int': 3689} |
| `memTotalKb` | {'int': 3689} |
| `otherPssKb` | {'int': 3689} |
| `processes` | {'int': 3689} |
| `pssFallbackProcesses` | {'int': 3689} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3689} |
| `boundedLogPssKb` | {'int': 3689} |
| `boxNodeOtherPssKb` | {'int': 3689} |
| `cookiePersistPssKb` | {'int': 3689} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3689} |
| `execDaemonWindowProcesses` | {'int': 3689} |
| `execDaemonWindowPssKb` | {'int': 3689} |
| `kind` | {'str': 3689} |
| `playwrightServerPssKb` | {'int': 3689} |
| `playwrightWorkerPssKb` | {'int': 3689} |
| `sandHostPssKb` | {'int': 3689} |
| `sessionSyncPssKb` | {'int': 3689} |
| `supervisorPssKb` | {'int': 3689} |
| `uaGovernorPssKb` | {'int': 3689} |
| `unrecognizedNodeProcesses` | {'int': 3689} |
| `unrecognizedNodePssKb` | {'int': 3689} |
| `webBotAuthPssKb` | {'int': 3689} |
| `windowRouterPssKb` | {'int': 3689} |
| `xfcePanelPssKb` | {'int': 3689} |
| `xvfbPssKb` | {'int': 3689} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 868} |
| `kind` | {'str': 868} |
| `source` | {'str': 868} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3689 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
