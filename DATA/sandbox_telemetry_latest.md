# sandbox_telemetry_parse — 2026-12-22 09:04:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7422639 lines=16099
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7243 |
| `process_role_sample` | 7243 |
| `store_fuse_start` | 1601 |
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
| `chromeBrowserPssKb` | {'int': 7243} |
| `chromeGpuPssKb` | {'int': 7243} |
| `chromeOtherPssKb` | {'int': 7243} |
| `chromeProcesses` | {'int': 7243} |
| `chromeProfiles` | {'int': 7243} |
| `chromeRendererMaxPssKb` | {'int': 7243} |
| `chromeRendererPssKb` | {'int': 7243} |
| `chromeRenderers` | {'int': 7243} |
| `chromeTabs` | {'int': 7243} |
| `chromeTabsProbedProfiles` | {'int': 7243} |
| `chromeUtilityPssKb` | {'int': 7243} |
| `desktopPssKb` | {'int': 7243} |
| `hostPssKb` | {'int': 7243} |
| `kind` | {'str': 7243} |
| `memAvailableKb` | {'int': 7243} |
| `memTotalKb` | {'int': 7243} |
| `otherPssKb` | {'int': 7243} |
| `processes` | {'int': 7243} |
| `pssFallbackProcesses` | {'int': 7243} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7243} |
| `boundedLogPssKb` | {'int': 7243} |
| `boxNodeOtherPssKb` | {'int': 7243} |
| `cookiePersistPssKb` | {'int': 7243} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7243} |
| `execDaemonWindowProcesses` | {'int': 7243} |
| `execDaemonWindowPssKb` | {'int': 7243} |
| `kind` | {'str': 7243} |
| `playwrightServerPssKb` | {'int': 7243} |
| `playwrightWorkerPssKb` | {'int': 7243} |
| `sandHostPssKb` | {'int': 7243} |
| `sessionSyncPssKb` | {'int': 7243} |
| `supervisorPssKb` | {'int': 7243} |
| `uaGovernorPssKb` | {'int': 7243} |
| `unrecognizedNodeProcesses` | {'int': 7243} |
| `unrecognizedNodePssKb` | {'int': 7243} |
| `webBotAuthPssKb` | {'int': 7243} |
| `windowRouterPssKb` | {'int': 7243} |
| `xfcePanelPssKb` | {'int': 7243} |
| `xvfbPssKb` | {'int': 7243} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1601} |
| `kind` | {'str': 1601} |
| `source` | {'str': 1601} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7243 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
