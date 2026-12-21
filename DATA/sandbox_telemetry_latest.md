# sandbox_telemetry_parse — 2026-12-21 20:42:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6900556 lines=14963
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6733 |
| `process_role_sample` | 6733 |
| `store_fuse_start` | 1485 |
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
| `chromeBrowserPssKb` | {'int': 6733} |
| `chromeGpuPssKb` | {'int': 6733} |
| `chromeOtherPssKb` | {'int': 6733} |
| `chromeProcesses` | {'int': 6733} |
| `chromeProfiles` | {'int': 6733} |
| `chromeRendererMaxPssKb` | {'int': 6733} |
| `chromeRendererPssKb` | {'int': 6733} |
| `chromeRenderers` | {'int': 6733} |
| `chromeTabs` | {'int': 6733} |
| `chromeTabsProbedProfiles` | {'int': 6733} |
| `chromeUtilityPssKb` | {'int': 6733} |
| `desktopPssKb` | {'int': 6733} |
| `hostPssKb` | {'int': 6733} |
| `kind` | {'str': 6733} |
| `memAvailableKb` | {'int': 6733} |
| `memTotalKb` | {'int': 6733} |
| `otherPssKb` | {'int': 6733} |
| `processes` | {'int': 6733} |
| `pssFallbackProcesses` | {'int': 6733} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6733} |
| `boundedLogPssKb` | {'int': 6733} |
| `boxNodeOtherPssKb` | {'int': 6733} |
| `cookiePersistPssKb` | {'int': 6733} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6733} |
| `execDaemonWindowProcesses` | {'int': 6733} |
| `execDaemonWindowPssKb` | {'int': 6733} |
| `kind` | {'str': 6733} |
| `playwrightServerPssKb` | {'int': 6733} |
| `playwrightWorkerPssKb` | {'int': 6733} |
| `sandHostPssKb` | {'int': 6733} |
| `sessionSyncPssKb` | {'int': 6733} |
| `supervisorPssKb` | {'int': 6733} |
| `uaGovernorPssKb` | {'int': 6733} |
| `unrecognizedNodeProcesses` | {'int': 6733} |
| `unrecognizedNodePssKb` | {'int': 6733} |
| `webBotAuthPssKb` | {'int': 6733} |
| `windowRouterPssKb` | {'int': 6733} |
| `xfcePanelPssKb` | {'int': 6733} |
| `xvfbPssKb` | {'int': 6733} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1485} |
| `kind` | {'str': 1485} |
| `source` | {'str': 1485} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6733 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
