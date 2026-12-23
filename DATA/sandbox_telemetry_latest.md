# sandbox_telemetry_parse — 2026-12-23 04:15:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8191496 lines=17773
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7990 |
| `process_role_sample` | 7990 |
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
| `chromeBrowserPssKb` | {'int': 7990} |
| `chromeGpuPssKb` | {'int': 7990} |
| `chromeOtherPssKb` | {'int': 7990} |
| `chromeProcesses` | {'int': 7990} |
| `chromeProfiles` | {'int': 7990} |
| `chromeRendererMaxPssKb` | {'int': 7990} |
| `chromeRendererPssKb` | {'int': 7990} |
| `chromeRenderers` | {'int': 7990} |
| `chromeTabs` | {'int': 7990} |
| `chromeTabsProbedProfiles` | {'int': 7990} |
| `chromeUtilityPssKb` | {'int': 7990} |
| `desktopPssKb` | {'int': 7990} |
| `hostPssKb` | {'int': 7990} |
| `kind` | {'str': 7990} |
| `memAvailableKb` | {'int': 7990} |
| `memTotalKb` | {'int': 7990} |
| `otherPssKb` | {'int': 7990} |
| `processes` | {'int': 7990} |
| `pssFallbackProcesses` | {'int': 7990} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7990} |
| `boundedLogPssKb` | {'int': 7990} |
| `boxNodeOtherPssKb` | {'int': 7990} |
| `cookiePersistPssKb` | {'int': 7990} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7990} |
| `execDaemonWindowProcesses` | {'int': 7990} |
| `execDaemonWindowPssKb` | {'int': 7990} |
| `kind` | {'str': 7990} |
| `playwrightServerPssKb` | {'int': 7990} |
| `playwrightWorkerPssKb` | {'int': 7990} |
| `sandHostPssKb` | {'int': 7990} |
| `sessionSyncPssKb` | {'int': 7990} |
| `supervisorPssKb` | {'int': 7990} |
| `uaGovernorPssKb` | {'int': 7990} |
| `unrecognizedNodeProcesses` | {'int': 7990} |
| `unrecognizedNodePssKb` | {'int': 7990} |
| `webBotAuthPssKb` | {'int': 7990} |
| `windowRouterPssKb` | {'int': 7990} |
| `xfcePanelPssKb` | {'int': 7990} |
| `xvfbPssKb` | {'int': 7990} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1781} |
| `kind` | {'str': 1781} |
| `source` | {'str': 1781} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7990 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
