# sandbox_telemetry_parse — 2026-12-16 11:43:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3591108 lines=7845
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3501 |
| `process_role_sample` | 3501 |
| `store_fuse_start` | 833 |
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
| `chromeBrowserPssKb` | {'int': 3501} |
| `chromeGpuPssKb` | {'int': 3501} |
| `chromeOtherPssKb` | {'int': 3501} |
| `chromeProcesses` | {'int': 3501} |
| `chromeProfiles` | {'int': 3501} |
| `chromeRendererMaxPssKb` | {'int': 3501} |
| `chromeRendererPssKb` | {'int': 3501} |
| `chromeRenderers` | {'int': 3501} |
| `chromeTabs` | {'int': 3501} |
| `chromeTabsProbedProfiles` | {'int': 3501} |
| `chromeUtilityPssKb` | {'int': 3501} |
| `desktopPssKb` | {'int': 3501} |
| `hostPssKb` | {'int': 3501} |
| `kind` | {'str': 3501} |
| `memAvailableKb` | {'int': 3501} |
| `memTotalKb` | {'int': 3501} |
| `otherPssKb` | {'int': 3501} |
| `processes` | {'int': 3501} |
| `pssFallbackProcesses` | {'int': 3501} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3501} |
| `boundedLogPssKb` | {'int': 3501} |
| `boxNodeOtherPssKb` | {'int': 3501} |
| `cookiePersistPssKb` | {'int': 3501} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3501} |
| `execDaemonWindowProcesses` | {'int': 3501} |
| `execDaemonWindowPssKb` | {'int': 3501} |
| `kind` | {'str': 3501} |
| `playwrightServerPssKb` | {'int': 3501} |
| `playwrightWorkerPssKb` | {'int': 3501} |
| `sandHostPssKb` | {'int': 3501} |
| `sessionSyncPssKb` | {'int': 3501} |
| `supervisorPssKb` | {'int': 3501} |
| `uaGovernorPssKb` | {'int': 3501} |
| `unrecognizedNodeProcesses` | {'int': 3501} |
| `unrecognizedNodePssKb` | {'int': 3501} |
| `webBotAuthPssKb` | {'int': 3501} |
| `windowRouterPssKb` | {'int': 3501} |
| `xfcePanelPssKb` | {'int': 3501} |
| `xvfbPssKb` | {'int': 3501} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 833} |
| `kind` | {'str': 833} |
| `source` | {'str': 833} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3501 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
