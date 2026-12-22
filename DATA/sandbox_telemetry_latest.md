# sandbox_telemetry_parse — 2026-12-22 22:21:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7950828 lines=17251
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7756 |
| `process_role_sample` | 7756 |
| `store_fuse_start` | 1727 |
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
| `chromeBrowserPssKb` | {'int': 7756} |
| `chromeGpuPssKb` | {'int': 7756} |
| `chromeOtherPssKb` | {'int': 7756} |
| `chromeProcesses` | {'int': 7756} |
| `chromeProfiles` | {'int': 7756} |
| `chromeRendererMaxPssKb` | {'int': 7756} |
| `chromeRendererPssKb` | {'int': 7756} |
| `chromeRenderers` | {'int': 7756} |
| `chromeTabs` | {'int': 7756} |
| `chromeTabsProbedProfiles` | {'int': 7756} |
| `chromeUtilityPssKb` | {'int': 7756} |
| `desktopPssKb` | {'int': 7756} |
| `hostPssKb` | {'int': 7756} |
| `kind` | {'str': 7756} |
| `memAvailableKb` | {'int': 7756} |
| `memTotalKb` | {'int': 7756} |
| `otherPssKb` | {'int': 7756} |
| `processes` | {'int': 7756} |
| `pssFallbackProcesses` | {'int': 7756} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7756} |
| `boundedLogPssKb` | {'int': 7756} |
| `boxNodeOtherPssKb` | {'int': 7756} |
| `cookiePersistPssKb` | {'int': 7756} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7756} |
| `execDaemonWindowProcesses` | {'int': 7756} |
| `execDaemonWindowPssKb` | {'int': 7756} |
| `kind` | {'str': 7756} |
| `playwrightServerPssKb` | {'int': 7756} |
| `playwrightWorkerPssKb` | {'int': 7756} |
| `sandHostPssKb` | {'int': 7756} |
| `sessionSyncPssKb` | {'int': 7756} |
| `supervisorPssKb` | {'int': 7756} |
| `uaGovernorPssKb` | {'int': 7756} |
| `unrecognizedNodeProcesses` | {'int': 7756} |
| `unrecognizedNodePssKb` | {'int': 7756} |
| `webBotAuthPssKb` | {'int': 7756} |
| `windowRouterPssKb` | {'int': 7756} |
| `xfcePanelPssKb` | {'int': 7756} |
| `xvfbPssKb` | {'int': 7756} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1727} |
| `kind` | {'str': 1727} |
| `source` | {'str': 1727} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7756 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
