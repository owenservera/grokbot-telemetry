# sandbox_telemetry_parse — 2026-12-18 23:00:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6229391 lines=13518
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6076 |
| `process_role_sample` | 6076 |
| `store_fuse_start` | 1356 |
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
| `chromeBrowserPssKb` | {'int': 6076} |
| `chromeGpuPssKb` | {'int': 6076} |
| `chromeOtherPssKb` | {'int': 6076} |
| `chromeProcesses` | {'int': 6076} |
| `chromeProfiles` | {'int': 6076} |
| `chromeRendererMaxPssKb` | {'int': 6076} |
| `chromeRendererPssKb` | {'int': 6076} |
| `chromeRenderers` | {'int': 6076} |
| `chromeTabs` | {'int': 6076} |
| `chromeTabsProbedProfiles` | {'int': 6076} |
| `chromeUtilityPssKb` | {'int': 6076} |
| `desktopPssKb` | {'int': 6076} |
| `hostPssKb` | {'int': 6076} |
| `kind` | {'str': 6076} |
| `memAvailableKb` | {'int': 6076} |
| `memTotalKb` | {'int': 6076} |
| `otherPssKb` | {'int': 6076} |
| `processes` | {'int': 6076} |
| `pssFallbackProcesses` | {'int': 6076} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6076} |
| `boundedLogPssKb` | {'int': 6076} |
| `boxNodeOtherPssKb` | {'int': 6076} |
| `cookiePersistPssKb` | {'int': 6076} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6076} |
| `execDaemonWindowProcesses` | {'int': 6076} |
| `execDaemonWindowPssKb` | {'int': 6076} |
| `kind` | {'str': 6076} |
| `playwrightServerPssKb` | {'int': 6076} |
| `playwrightWorkerPssKb` | {'int': 6076} |
| `sandHostPssKb` | {'int': 6076} |
| `sessionSyncPssKb` | {'int': 6076} |
| `supervisorPssKb` | {'int': 6076} |
| `uaGovernorPssKb` | {'int': 6076} |
| `unrecognizedNodeProcesses` | {'int': 6076} |
| `unrecognizedNodePssKb` | {'int': 6076} |
| `webBotAuthPssKb` | {'int': 6076} |
| `windowRouterPssKb` | {'int': 6076} |
| `xfcePanelPssKb` | {'int': 6076} |
| `xvfbPssKb` | {'int': 6076} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1356} |
| `kind` | {'str': 1356} |
| `source` | {'str': 1356} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6076 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
