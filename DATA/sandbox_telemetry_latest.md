# sandbox_telemetry_parse — 2026-12-22 23:05:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7977800 lines=17312
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7782 |
| `process_role_sample` | 7782 |
| `store_fuse_start` | 1736 |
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
| `chromeBrowserPssKb` | {'int': 7782} |
| `chromeGpuPssKb` | {'int': 7782} |
| `chromeOtherPssKb` | {'int': 7782} |
| `chromeProcesses` | {'int': 7782} |
| `chromeProfiles` | {'int': 7782} |
| `chromeRendererMaxPssKb` | {'int': 7782} |
| `chromeRendererPssKb` | {'int': 7782} |
| `chromeRenderers` | {'int': 7782} |
| `chromeTabs` | {'int': 7782} |
| `chromeTabsProbedProfiles` | {'int': 7782} |
| `chromeUtilityPssKb` | {'int': 7782} |
| `desktopPssKb` | {'int': 7782} |
| `hostPssKb` | {'int': 7782} |
| `kind` | {'str': 7782} |
| `memAvailableKb` | {'int': 7782} |
| `memTotalKb` | {'int': 7782} |
| `otherPssKb` | {'int': 7782} |
| `processes` | {'int': 7782} |
| `pssFallbackProcesses` | {'int': 7782} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7782} |
| `boundedLogPssKb` | {'int': 7782} |
| `boxNodeOtherPssKb` | {'int': 7782} |
| `cookiePersistPssKb` | {'int': 7782} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7782} |
| `execDaemonWindowProcesses` | {'int': 7782} |
| `execDaemonWindowPssKb` | {'int': 7782} |
| `kind` | {'str': 7782} |
| `playwrightServerPssKb` | {'int': 7782} |
| `playwrightWorkerPssKb` | {'int': 7782} |
| `sandHostPssKb` | {'int': 7782} |
| `sessionSyncPssKb` | {'int': 7782} |
| `supervisorPssKb` | {'int': 7782} |
| `uaGovernorPssKb` | {'int': 7782} |
| `unrecognizedNodeProcesses` | {'int': 7782} |
| `unrecognizedNodePssKb` | {'int': 7782} |
| `webBotAuthPssKb` | {'int': 7782} |
| `windowRouterPssKb` | {'int': 7782} |
| `xfcePanelPssKb` | {'int': 7782} |
| `xvfbPssKb` | {'int': 7782} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1736} |
| `kind` | {'str': 1736} |
| `source` | {'str': 1736} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7782 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
