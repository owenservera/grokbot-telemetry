# sandbox_telemetry_parse — 2026-12-18 22:12:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6189640 lines=13433
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6037 |
| `process_role_sample` | 6037 |
| `store_fuse_start` | 1349 |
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
| `chromeBrowserPssKb` | {'int': 6037} |
| `chromeGpuPssKb` | {'int': 6037} |
| `chromeOtherPssKb` | {'int': 6037} |
| `chromeProcesses` | {'int': 6037} |
| `chromeProfiles` | {'int': 6037} |
| `chromeRendererMaxPssKb` | {'int': 6037} |
| `chromeRendererPssKb` | {'int': 6037} |
| `chromeRenderers` | {'int': 6037} |
| `chromeTabs` | {'int': 6037} |
| `chromeTabsProbedProfiles` | {'int': 6037} |
| `chromeUtilityPssKb` | {'int': 6037} |
| `desktopPssKb` | {'int': 6037} |
| `hostPssKb` | {'int': 6037} |
| `kind` | {'str': 6037} |
| `memAvailableKb` | {'int': 6037} |
| `memTotalKb` | {'int': 6037} |
| `otherPssKb` | {'int': 6037} |
| `processes` | {'int': 6037} |
| `pssFallbackProcesses` | {'int': 6037} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6037} |
| `boundedLogPssKb` | {'int': 6037} |
| `boxNodeOtherPssKb` | {'int': 6037} |
| `cookiePersistPssKb` | {'int': 6037} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6037} |
| `execDaemonWindowProcesses` | {'int': 6037} |
| `execDaemonWindowPssKb` | {'int': 6037} |
| `kind` | {'str': 6037} |
| `playwrightServerPssKb` | {'int': 6037} |
| `playwrightWorkerPssKb` | {'int': 6037} |
| `sandHostPssKb` | {'int': 6037} |
| `sessionSyncPssKb` | {'int': 6037} |
| `supervisorPssKb` | {'int': 6037} |
| `uaGovernorPssKb` | {'int': 6037} |
| `unrecognizedNodeProcesses` | {'int': 6037} |
| `unrecognizedNodePssKb` | {'int': 6037} |
| `webBotAuthPssKb` | {'int': 6037} |
| `windowRouterPssKb` | {'int': 6037} |
| `xfcePanelPssKb` | {'int': 6037} |
| `xvfbPssKb` | {'int': 6037} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1349} |
| `kind` | {'str': 1349} |
| `source` | {'str': 1349} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6037 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
