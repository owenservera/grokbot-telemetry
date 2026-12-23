# sandbox_telemetry_parse — 2026-12-23 04:12:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8188463 lines=17767
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7987 |
| `process_role_sample` | 7987 |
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
| `chromeBrowserPssKb` | {'int': 7987} |
| `chromeGpuPssKb` | {'int': 7987} |
| `chromeOtherPssKb` | {'int': 7987} |
| `chromeProcesses` | {'int': 7987} |
| `chromeProfiles` | {'int': 7987} |
| `chromeRendererMaxPssKb` | {'int': 7987} |
| `chromeRendererPssKb` | {'int': 7987} |
| `chromeRenderers` | {'int': 7987} |
| `chromeTabs` | {'int': 7987} |
| `chromeTabsProbedProfiles` | {'int': 7987} |
| `chromeUtilityPssKb` | {'int': 7987} |
| `desktopPssKb` | {'int': 7987} |
| `hostPssKb` | {'int': 7987} |
| `kind` | {'str': 7987} |
| `memAvailableKb` | {'int': 7987} |
| `memTotalKb` | {'int': 7987} |
| `otherPssKb` | {'int': 7987} |
| `processes` | {'int': 7987} |
| `pssFallbackProcesses` | {'int': 7987} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7987} |
| `boundedLogPssKb` | {'int': 7987} |
| `boxNodeOtherPssKb` | {'int': 7987} |
| `cookiePersistPssKb` | {'int': 7987} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7987} |
| `execDaemonWindowProcesses` | {'int': 7987} |
| `execDaemonWindowPssKb` | {'int': 7987} |
| `kind` | {'str': 7987} |
| `playwrightServerPssKb` | {'int': 7987} |
| `playwrightWorkerPssKb` | {'int': 7987} |
| `sandHostPssKb` | {'int': 7987} |
| `sessionSyncPssKb` | {'int': 7987} |
| `supervisorPssKb` | {'int': 7987} |
| `uaGovernorPssKb` | {'int': 7987} |
| `unrecognizedNodeProcesses` | {'int': 7987} |
| `unrecognizedNodePssKb` | {'int': 7987} |
| `webBotAuthPssKb` | {'int': 7987} |
| `windowRouterPssKb` | {'int': 7987} |
| `xfcePanelPssKb` | {'int': 7987} |
| `xvfbPssKb` | {'int': 7987} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1781} |
| `kind` | {'str': 1781} |
| `source` | {'str': 1781} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7987 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
