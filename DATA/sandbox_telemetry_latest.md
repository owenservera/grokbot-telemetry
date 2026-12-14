# sandbox_telemetry_parse — 2026-12-14 20:52:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1916614 lines=4226
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1871 |
| `process_role_sample` | 1871 |
| `store_fuse_start` | 476 |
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
| `chromeBrowserPssKb` | {'int': 1871} |
| `chromeGpuPssKb` | {'int': 1871} |
| `chromeOtherPssKb` | {'int': 1871} |
| `chromeProcesses` | {'int': 1871} |
| `chromeProfiles` | {'int': 1871} |
| `chromeRendererMaxPssKb` | {'int': 1871} |
| `chromeRendererPssKb` | {'int': 1871} |
| `chromeRenderers` | {'int': 1871} |
| `chromeTabs` | {'int': 1871} |
| `chromeTabsProbedProfiles` | {'int': 1871} |
| `chromeUtilityPssKb` | {'int': 1871} |
| `desktopPssKb` | {'int': 1871} |
| `hostPssKb` | {'int': 1871} |
| `kind` | {'str': 1871} |
| `memAvailableKb` | {'int': 1871} |
| `memTotalKb` | {'int': 1871} |
| `otherPssKb` | {'int': 1871} |
| `processes` | {'int': 1871} |
| `pssFallbackProcesses` | {'int': 1871} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1871} |
| `boundedLogPssKb` | {'int': 1871} |
| `boxNodeOtherPssKb` | {'int': 1871} |
| `cookiePersistPssKb` | {'int': 1871} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1871} |
| `execDaemonWindowProcesses` | {'int': 1871} |
| `execDaemonWindowPssKb` | {'int': 1871} |
| `kind` | {'str': 1871} |
| `playwrightServerPssKb` | {'int': 1871} |
| `playwrightWorkerPssKb` | {'int': 1871} |
| `sandHostPssKb` | {'int': 1871} |
| `sessionSyncPssKb` | {'int': 1871} |
| `supervisorPssKb` | {'int': 1871} |
| `uaGovernorPssKb` | {'int': 1871} |
| `unrecognizedNodeProcesses` | {'int': 1871} |
| `unrecognizedNodePssKb` | {'int': 1871} |
| `webBotAuthPssKb` | {'int': 1871} |
| `windowRouterPssKb` | {'int': 1871} |
| `xfcePanelPssKb` | {'int': 1871} |
| `xvfbPssKb` | {'int': 1871} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 476} |
| `kind` | {'str': 476} |
| `source` | {'str': 476} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1871 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
