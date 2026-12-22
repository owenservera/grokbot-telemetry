# sandbox_telemetry_parse — 2026-12-23 00:55:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8056934 lines=17483
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7859 |
| `process_role_sample` | 7859 |
| `store_fuse_start` | 1753 |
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
| `chromeBrowserPssKb` | {'int': 7859} |
| `chromeGpuPssKb` | {'int': 7859} |
| `chromeOtherPssKb` | {'int': 7859} |
| `chromeProcesses` | {'int': 7859} |
| `chromeProfiles` | {'int': 7859} |
| `chromeRendererMaxPssKb` | {'int': 7859} |
| `chromeRendererPssKb` | {'int': 7859} |
| `chromeRenderers` | {'int': 7859} |
| `chromeTabs` | {'int': 7859} |
| `chromeTabsProbedProfiles` | {'int': 7859} |
| `chromeUtilityPssKb` | {'int': 7859} |
| `desktopPssKb` | {'int': 7859} |
| `hostPssKb` | {'int': 7859} |
| `kind` | {'str': 7859} |
| `memAvailableKb` | {'int': 7859} |
| `memTotalKb` | {'int': 7859} |
| `otherPssKb` | {'int': 7859} |
| `processes` | {'int': 7859} |
| `pssFallbackProcesses` | {'int': 7859} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7859} |
| `boundedLogPssKb` | {'int': 7859} |
| `boxNodeOtherPssKb` | {'int': 7859} |
| `cookiePersistPssKb` | {'int': 7859} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7859} |
| `execDaemonWindowProcesses` | {'int': 7859} |
| `execDaemonWindowPssKb` | {'int': 7859} |
| `kind` | {'str': 7859} |
| `playwrightServerPssKb` | {'int': 7859} |
| `playwrightWorkerPssKb` | {'int': 7859} |
| `sandHostPssKb` | {'int': 7859} |
| `sessionSyncPssKb` | {'int': 7859} |
| `supervisorPssKb` | {'int': 7859} |
| `uaGovernorPssKb` | {'int': 7859} |
| `unrecognizedNodeProcesses` | {'int': 7859} |
| `unrecognizedNodePssKb` | {'int': 7859} |
| `webBotAuthPssKb` | {'int': 7859} |
| `windowRouterPssKb` | {'int': 7859} |
| `xfcePanelPssKb` | {'int': 7859} |
| `xvfbPssKb` | {'int': 7859} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1753} |
| `kind` | {'str': 1753} |
| `source` | {'str': 1753} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7859 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
