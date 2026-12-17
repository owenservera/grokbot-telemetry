# sandbox_telemetry_parse — 2026-12-17 14:25:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4829601 lines=10487
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4709 |
| `process_role_sample` | 4709 |
| `store_fuse_start` | 1059 |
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
| `chromeBrowserPssKb` | {'int': 4709} |
| `chromeGpuPssKb` | {'int': 4709} |
| `chromeOtherPssKb` | {'int': 4709} |
| `chromeProcesses` | {'int': 4709} |
| `chromeProfiles` | {'int': 4709} |
| `chromeRendererMaxPssKb` | {'int': 4709} |
| `chromeRendererPssKb` | {'int': 4709} |
| `chromeRenderers` | {'int': 4709} |
| `chromeTabs` | {'int': 4709} |
| `chromeTabsProbedProfiles` | {'int': 4709} |
| `chromeUtilityPssKb` | {'int': 4709} |
| `desktopPssKb` | {'int': 4709} |
| `hostPssKb` | {'int': 4709} |
| `kind` | {'str': 4709} |
| `memAvailableKb` | {'int': 4709} |
| `memTotalKb` | {'int': 4709} |
| `otherPssKb` | {'int': 4709} |
| `processes` | {'int': 4709} |
| `pssFallbackProcesses` | {'int': 4709} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4709} |
| `boundedLogPssKb` | {'int': 4709} |
| `boxNodeOtherPssKb` | {'int': 4709} |
| `cookiePersistPssKb` | {'int': 4709} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4709} |
| `execDaemonWindowProcesses` | {'int': 4709} |
| `execDaemonWindowPssKb` | {'int': 4709} |
| `kind` | {'str': 4709} |
| `playwrightServerPssKb` | {'int': 4709} |
| `playwrightWorkerPssKb` | {'int': 4709} |
| `sandHostPssKb` | {'int': 4709} |
| `sessionSyncPssKb` | {'int': 4709} |
| `supervisorPssKb` | {'int': 4709} |
| `uaGovernorPssKb` | {'int': 4709} |
| `unrecognizedNodeProcesses` | {'int': 4709} |
| `unrecognizedNodePssKb` | {'int': 4709} |
| `webBotAuthPssKb` | {'int': 4709} |
| `windowRouterPssKb` | {'int': 4709} |
| `xfcePanelPssKb` | {'int': 4709} |
| `xvfbPssKb` | {'int': 4709} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1059} |
| `kind` | {'str': 1059} |
| `source` | {'str': 1059} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4709 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
