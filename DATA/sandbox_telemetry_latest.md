# sandbox_telemetry_parse — 2026-12-16 21:00:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4018222 lines=8751
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3918 |
| `process_role_sample` | 3918 |
| `store_fuse_start` | 905 |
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
| `chromeBrowserPssKb` | {'int': 3918} |
| `chromeGpuPssKb` | {'int': 3918} |
| `chromeOtherPssKb` | {'int': 3918} |
| `chromeProcesses` | {'int': 3918} |
| `chromeProfiles` | {'int': 3918} |
| `chromeRendererMaxPssKb` | {'int': 3918} |
| `chromeRendererPssKb` | {'int': 3918} |
| `chromeRenderers` | {'int': 3918} |
| `chromeTabs` | {'int': 3918} |
| `chromeTabsProbedProfiles` | {'int': 3918} |
| `chromeUtilityPssKb` | {'int': 3918} |
| `desktopPssKb` | {'int': 3918} |
| `hostPssKb` | {'int': 3918} |
| `kind` | {'str': 3918} |
| `memAvailableKb` | {'int': 3918} |
| `memTotalKb` | {'int': 3918} |
| `otherPssKb` | {'int': 3918} |
| `processes` | {'int': 3918} |
| `pssFallbackProcesses` | {'int': 3918} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3918} |
| `boundedLogPssKb` | {'int': 3918} |
| `boxNodeOtherPssKb` | {'int': 3918} |
| `cookiePersistPssKb` | {'int': 3918} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3918} |
| `execDaemonWindowProcesses` | {'int': 3918} |
| `execDaemonWindowPssKb` | {'int': 3918} |
| `kind` | {'str': 3918} |
| `playwrightServerPssKb` | {'int': 3918} |
| `playwrightWorkerPssKb` | {'int': 3918} |
| `sandHostPssKb` | {'int': 3918} |
| `sessionSyncPssKb` | {'int': 3918} |
| `supervisorPssKb` | {'int': 3918} |
| `uaGovernorPssKb` | {'int': 3918} |
| `unrecognizedNodeProcesses` | {'int': 3918} |
| `unrecognizedNodePssKb` | {'int': 3918} |
| `webBotAuthPssKb` | {'int': 3918} |
| `windowRouterPssKb` | {'int': 3918} |
| `xfcePanelPssKb` | {'int': 3918} |
| `xvfbPssKb` | {'int': 3918} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 905} |
| `kind` | {'str': 905} |
| `source` | {'str': 905} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3918 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
