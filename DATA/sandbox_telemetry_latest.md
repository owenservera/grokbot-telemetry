# sandbox_telemetry_parse — 2026-12-15 11:23:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2539017 lines=5574
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2477 |
| `process_role_sample` | 2477 |
| `store_fuse_start` | 612 |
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
| `chromeBrowserPssKb` | {'int': 2477} |
| `chromeGpuPssKb` | {'int': 2477} |
| `chromeOtherPssKb` | {'int': 2477} |
| `chromeProcesses` | {'int': 2477} |
| `chromeProfiles` | {'int': 2477} |
| `chromeRendererMaxPssKb` | {'int': 2477} |
| `chromeRendererPssKb` | {'int': 2477} |
| `chromeRenderers` | {'int': 2477} |
| `chromeTabs` | {'int': 2477} |
| `chromeTabsProbedProfiles` | {'int': 2477} |
| `chromeUtilityPssKb` | {'int': 2477} |
| `desktopPssKb` | {'int': 2477} |
| `hostPssKb` | {'int': 2477} |
| `kind` | {'str': 2477} |
| `memAvailableKb` | {'int': 2477} |
| `memTotalKb` | {'int': 2477} |
| `otherPssKb` | {'int': 2477} |
| `processes` | {'int': 2477} |
| `pssFallbackProcesses` | {'int': 2477} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2477} |
| `boundedLogPssKb` | {'int': 2477} |
| `boxNodeOtherPssKb` | {'int': 2477} |
| `cookiePersistPssKb` | {'int': 2477} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2477} |
| `execDaemonWindowProcesses` | {'int': 2477} |
| `execDaemonWindowPssKb` | {'int': 2477} |
| `kind` | {'str': 2477} |
| `playwrightServerPssKb` | {'int': 2477} |
| `playwrightWorkerPssKb` | {'int': 2477} |
| `sandHostPssKb` | {'int': 2477} |
| `sessionSyncPssKb` | {'int': 2477} |
| `supervisorPssKb` | {'int': 2477} |
| `uaGovernorPssKb` | {'int': 2477} |
| `unrecognizedNodeProcesses` | {'int': 2477} |
| `unrecognizedNodePssKb` | {'int': 2477} |
| `webBotAuthPssKb` | {'int': 2477} |
| `windowRouterPssKb` | {'int': 2477} |
| `xfcePanelPssKb` | {'int': 2477} |
| `xvfbPssKb` | {'int': 2477} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 612} |
| `kind` | {'str': 612} |
| `source` | {'str': 612} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2477 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
