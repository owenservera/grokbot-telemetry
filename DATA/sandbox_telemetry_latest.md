# sandbox_telemetry_parse — 2026-12-23 04:13:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8189474 lines=17769
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7988 |
| `process_role_sample` | 7988 |
| `store_fuse_start` | 1781 |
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
| `chromeBrowserPssKb` | {'int': 7988} |
| `chromeGpuPssKb` | {'int': 7988} |
| `chromeOtherPssKb` | {'int': 7988} |
| `chromeProcesses` | {'int': 7988} |
| `chromeProfiles` | {'int': 7988} |
| `chromeRendererMaxPssKb` | {'int': 7988} |
| `chromeRendererPssKb` | {'int': 7988} |
| `chromeRenderers` | {'int': 7988} |
| `chromeTabs` | {'int': 7988} |
| `chromeTabsProbedProfiles` | {'int': 7988} |
| `chromeUtilityPssKb` | {'int': 7988} |
| `desktopPssKb` | {'int': 7988} |
| `hostPssKb` | {'int': 7988} |
| `kind` | {'str': 7988} |
| `memAvailableKb` | {'int': 7988} |
| `memTotalKb` | {'int': 7988} |
| `otherPssKb` | {'int': 7988} |
| `processes` | {'int': 7988} |
| `pssFallbackProcesses` | {'int': 7988} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7988} |
| `boundedLogPssKb` | {'int': 7988} |
| `boxNodeOtherPssKb` | {'int': 7988} |
| `cookiePersistPssKb` | {'int': 7988} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7988} |
| `execDaemonWindowProcesses` | {'int': 7988} |
| `execDaemonWindowPssKb` | {'int': 7988} |
| `kind` | {'str': 7988} |
| `playwrightServerPssKb` | {'int': 7988} |
| `playwrightWorkerPssKb` | {'int': 7988} |
| `sandHostPssKb` | {'int': 7988} |
| `sessionSyncPssKb` | {'int': 7988} |
| `supervisorPssKb` | {'int': 7988} |
| `uaGovernorPssKb` | {'int': 7988} |
| `unrecognizedNodeProcesses` | {'int': 7988} |
| `unrecognizedNodePssKb` | {'int': 7988} |
| `webBotAuthPssKb` | {'int': 7988} |
| `windowRouterPssKb` | {'int': 7988} |
| `xfcePanelPssKb` | {'int': 7988} |
| `xvfbPssKb` | {'int': 7988} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1781} |
| `kind` | {'str': 1781} |
| `source` | {'str': 1781} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7988 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
