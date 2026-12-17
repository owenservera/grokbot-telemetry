# sandbox_telemetry_parse — 2026-12-17 06:03:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4434938 lines=9645
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4324 |
| `process_role_sample` | 4324 |
| `store_fuse_start` | 987 |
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
| `chromeBrowserPssKb` | {'int': 4324} |
| `chromeGpuPssKb` | {'int': 4324} |
| `chromeOtherPssKb` | {'int': 4324} |
| `chromeProcesses` | {'int': 4324} |
| `chromeProfiles` | {'int': 4324} |
| `chromeRendererMaxPssKb` | {'int': 4324} |
| `chromeRendererPssKb` | {'int': 4324} |
| `chromeRenderers` | {'int': 4324} |
| `chromeTabs` | {'int': 4324} |
| `chromeTabsProbedProfiles` | {'int': 4324} |
| `chromeUtilityPssKb` | {'int': 4324} |
| `desktopPssKb` | {'int': 4324} |
| `hostPssKb` | {'int': 4324} |
| `kind` | {'str': 4324} |
| `memAvailableKb` | {'int': 4324} |
| `memTotalKb` | {'int': 4324} |
| `otherPssKb` | {'int': 4324} |
| `processes` | {'int': 4324} |
| `pssFallbackProcesses` | {'int': 4324} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4324} |
| `boundedLogPssKb` | {'int': 4324} |
| `boxNodeOtherPssKb` | {'int': 4324} |
| `cookiePersistPssKb` | {'int': 4324} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4324} |
| `execDaemonWindowProcesses` | {'int': 4324} |
| `execDaemonWindowPssKb` | {'int': 4324} |
| `kind` | {'str': 4324} |
| `playwrightServerPssKb` | {'int': 4324} |
| `playwrightWorkerPssKb` | {'int': 4324} |
| `sandHostPssKb` | {'int': 4324} |
| `sessionSyncPssKb` | {'int': 4324} |
| `supervisorPssKb` | {'int': 4324} |
| `uaGovernorPssKb` | {'int': 4324} |
| `unrecognizedNodeProcesses` | {'int': 4324} |
| `unrecognizedNodePssKb` | {'int': 4324} |
| `webBotAuthPssKb` | {'int': 4324} |
| `windowRouterPssKb` | {'int': 4324} |
| `xfcePanelPssKb` | {'int': 4324} |
| `xvfbPssKb` | {'int': 4324} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 987} |
| `kind` | {'str': 987} |
| `source` | {'str': 987} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4324 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
