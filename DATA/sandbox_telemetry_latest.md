# sandbox_telemetry_parse — 2026-12-23 04:21:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8197637 lines=17786
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7996 |
| `process_role_sample` | 7996 |
| `store_fuse_start` | 1782 |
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
| `chromeBrowserPssKb` | {'int': 7996} |
| `chromeGpuPssKb` | {'int': 7996} |
| `chromeOtherPssKb` | {'int': 7996} |
| `chromeProcesses` | {'int': 7996} |
| `chromeProfiles` | {'int': 7996} |
| `chromeRendererMaxPssKb` | {'int': 7996} |
| `chromeRendererPssKb` | {'int': 7996} |
| `chromeRenderers` | {'int': 7996} |
| `chromeTabs` | {'int': 7996} |
| `chromeTabsProbedProfiles` | {'int': 7996} |
| `chromeUtilityPssKb` | {'int': 7996} |
| `desktopPssKb` | {'int': 7996} |
| `hostPssKb` | {'int': 7996} |
| `kind` | {'str': 7996} |
| `memAvailableKb` | {'int': 7996} |
| `memTotalKb` | {'int': 7996} |
| `otherPssKb` | {'int': 7996} |
| `processes` | {'int': 7996} |
| `pssFallbackProcesses` | {'int': 7996} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7996} |
| `boundedLogPssKb` | {'int': 7996} |
| `boxNodeOtherPssKb` | {'int': 7996} |
| `cookiePersistPssKb` | {'int': 7996} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7996} |
| `execDaemonWindowProcesses` | {'int': 7996} |
| `execDaemonWindowPssKb` | {'int': 7996} |
| `kind` | {'str': 7996} |
| `playwrightServerPssKb` | {'int': 7996} |
| `playwrightWorkerPssKb` | {'int': 7996} |
| `sandHostPssKb` | {'int': 7996} |
| `sessionSyncPssKb` | {'int': 7996} |
| `supervisorPssKb` | {'int': 7996} |
| `uaGovernorPssKb` | {'int': 7996} |
| `unrecognizedNodeProcesses` | {'int': 7996} |
| `unrecognizedNodePssKb` | {'int': 7996} |
| `webBotAuthPssKb` | {'int': 7996} |
| `windowRouterPssKb` | {'int': 7996} |
| `xfcePanelPssKb` | {'int': 7996} |
| `xvfbPssKb` | {'int': 7996} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1782} |
| `kind` | {'str': 1782} |
| `source` | {'str': 1782} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7996 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
