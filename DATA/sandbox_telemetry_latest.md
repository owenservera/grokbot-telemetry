# sandbox_telemetry_parse — 2026-12-14 19:33:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1863034 lines=4108
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1819 |
| `process_role_sample` | 1819 |
| `store_fuse_start` | 462 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1819} |
| `chromeGpuPssKb` | {'int': 1819} |
| `chromeOtherPssKb` | {'int': 1819} |
| `chromeProcesses` | {'int': 1819} |
| `chromeProfiles` | {'int': 1819} |
| `chromeRendererMaxPssKb` | {'int': 1819} |
| `chromeRendererPssKb` | {'int': 1819} |
| `chromeRenderers` | {'int': 1819} |
| `chromeTabs` | {'int': 1819} |
| `chromeTabsProbedProfiles` | {'int': 1819} |
| `chromeUtilityPssKb` | {'int': 1819} |
| `desktopPssKb` | {'int': 1819} |
| `hostPssKb` | {'int': 1819} |
| `kind` | {'str': 1819} |
| `memAvailableKb` | {'int': 1819} |
| `memTotalKb` | {'int': 1819} |
| `otherPssKb` | {'int': 1819} |
| `processes` | {'int': 1819} |
| `pssFallbackProcesses` | {'int': 1819} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1819} |
| `boundedLogPssKb` | {'int': 1819} |
| `boxNodeOtherPssKb` | {'int': 1819} |
| `cookiePersistPssKb` | {'int': 1819} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1819} |
| `execDaemonWindowProcesses` | {'int': 1819} |
| `execDaemonWindowPssKb` | {'int': 1819} |
| `kind` | {'str': 1819} |
| `playwrightServerPssKb` | {'int': 1819} |
| `playwrightWorkerPssKb` | {'int': 1819} |
| `sandHostPssKb` | {'int': 1819} |
| `sessionSyncPssKb` | {'int': 1819} |
| `supervisorPssKb` | {'int': 1819} |
| `uaGovernorPssKb` | {'int': 1819} |
| `unrecognizedNodeProcesses` | {'int': 1819} |
| `unrecognizedNodePssKb` | {'int': 1819} |
| `webBotAuthPssKb` | {'int': 1819} |
| `windowRouterPssKb` | {'int': 1819} |
| `xfcePanelPssKb` | {'int': 1819} |
| `xvfbPssKb` | {'int': 1819} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 462} |
| `kind` | {'str': 462} |
| `source` | {'str': 462} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1819 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
