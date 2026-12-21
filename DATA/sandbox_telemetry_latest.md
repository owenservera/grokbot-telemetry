# sandbox_telemetry_parse — 2026-12-22 00:53:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7080338 lines=15352
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6909 |
| `process_role_sample` | 6909 |
| `store_fuse_start` | 1522 |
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
| `chromeBrowserPssKb` | {'int': 6909} |
| `chromeGpuPssKb` | {'int': 6909} |
| `chromeOtherPssKb` | {'int': 6909} |
| `chromeProcesses` | {'int': 6909} |
| `chromeProfiles` | {'int': 6909} |
| `chromeRendererMaxPssKb` | {'int': 6909} |
| `chromeRendererPssKb` | {'int': 6909} |
| `chromeRenderers` | {'int': 6909} |
| `chromeTabs` | {'int': 6909} |
| `chromeTabsProbedProfiles` | {'int': 6909} |
| `chromeUtilityPssKb` | {'int': 6909} |
| `desktopPssKb` | {'int': 6909} |
| `hostPssKb` | {'int': 6909} |
| `kind` | {'str': 6909} |
| `memAvailableKb` | {'int': 6909} |
| `memTotalKb` | {'int': 6909} |
| `otherPssKb` | {'int': 6909} |
| `processes` | {'int': 6909} |
| `pssFallbackProcesses` | {'int': 6909} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6909} |
| `boundedLogPssKb` | {'int': 6909} |
| `boxNodeOtherPssKb` | {'int': 6909} |
| `cookiePersistPssKb` | {'int': 6909} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6909} |
| `execDaemonWindowProcesses` | {'int': 6909} |
| `execDaemonWindowPssKb` | {'int': 6909} |
| `kind` | {'str': 6909} |
| `playwrightServerPssKb` | {'int': 6909} |
| `playwrightWorkerPssKb` | {'int': 6909} |
| `sandHostPssKb` | {'int': 6909} |
| `sessionSyncPssKb` | {'int': 6909} |
| `supervisorPssKb` | {'int': 6909} |
| `uaGovernorPssKb` | {'int': 6909} |
| `unrecognizedNodeProcesses` | {'int': 6909} |
| `unrecognizedNodePssKb` | {'int': 6909} |
| `webBotAuthPssKb` | {'int': 6909} |
| `windowRouterPssKb` | {'int': 6909} |
| `xfcePanelPssKb` | {'int': 6909} |
| `xvfbPssKb` | {'int': 6909} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1522} |
| `kind` | {'str': 1522} |
| `source` | {'str': 1522} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6909 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
