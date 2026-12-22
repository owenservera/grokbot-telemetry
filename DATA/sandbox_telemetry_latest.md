# sandbox_telemetry_parse — 2026-12-22 16:00:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7700369 lines=16702
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7513 |
| `process_role_sample` | 7513 |
| `store_fuse_start` | 1664 |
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
| `chromeBrowserPssKb` | {'int': 7513} |
| `chromeGpuPssKb` | {'int': 7513} |
| `chromeOtherPssKb` | {'int': 7513} |
| `chromeProcesses` | {'int': 7513} |
| `chromeProfiles` | {'int': 7513} |
| `chromeRendererMaxPssKb` | {'int': 7513} |
| `chromeRendererPssKb` | {'int': 7513} |
| `chromeRenderers` | {'int': 7513} |
| `chromeTabs` | {'int': 7513} |
| `chromeTabsProbedProfiles` | {'int': 7513} |
| `chromeUtilityPssKb` | {'int': 7513} |
| `desktopPssKb` | {'int': 7513} |
| `hostPssKb` | {'int': 7513} |
| `kind` | {'str': 7513} |
| `memAvailableKb` | {'int': 7513} |
| `memTotalKb` | {'int': 7513} |
| `otherPssKb` | {'int': 7513} |
| `processes` | {'int': 7513} |
| `pssFallbackProcesses` | {'int': 7513} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7513} |
| `boundedLogPssKb` | {'int': 7513} |
| `boxNodeOtherPssKb` | {'int': 7513} |
| `cookiePersistPssKb` | {'int': 7513} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7513} |
| `execDaemonWindowProcesses` | {'int': 7513} |
| `execDaemonWindowPssKb` | {'int': 7513} |
| `kind` | {'str': 7513} |
| `playwrightServerPssKb` | {'int': 7513} |
| `playwrightWorkerPssKb` | {'int': 7513} |
| `sandHostPssKb` | {'int': 7513} |
| `sessionSyncPssKb` | {'int': 7513} |
| `supervisorPssKb` | {'int': 7513} |
| `uaGovernorPssKb` | {'int': 7513} |
| `unrecognizedNodeProcesses` | {'int': 7513} |
| `unrecognizedNodePssKb` | {'int': 7513} |
| `webBotAuthPssKb` | {'int': 7513} |
| `windowRouterPssKb` | {'int': 7513} |
| `xfcePanelPssKb` | {'int': 7513} |
| `xvfbPssKb` | {'int': 7513} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1664} |
| `kind` | {'str': 1664} |
| `source` | {'str': 1664} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7513 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
