# sandbox_telemetry_parse — 2026-12-22 07:43:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7365045 lines=15974
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7187 |
| `process_role_sample` | 7187 |
| `store_fuse_start` | 1588 |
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
| `chromeBrowserPssKb` | {'int': 7187} |
| `chromeGpuPssKb` | {'int': 7187} |
| `chromeOtherPssKb` | {'int': 7187} |
| `chromeProcesses` | {'int': 7187} |
| `chromeProfiles` | {'int': 7187} |
| `chromeRendererMaxPssKb` | {'int': 7187} |
| `chromeRendererPssKb` | {'int': 7187} |
| `chromeRenderers` | {'int': 7187} |
| `chromeTabs` | {'int': 7187} |
| `chromeTabsProbedProfiles` | {'int': 7187} |
| `chromeUtilityPssKb` | {'int': 7187} |
| `desktopPssKb` | {'int': 7187} |
| `hostPssKb` | {'int': 7187} |
| `kind` | {'str': 7187} |
| `memAvailableKb` | {'int': 7187} |
| `memTotalKb` | {'int': 7187} |
| `otherPssKb` | {'int': 7187} |
| `processes` | {'int': 7187} |
| `pssFallbackProcesses` | {'int': 7187} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7187} |
| `boundedLogPssKb` | {'int': 7187} |
| `boxNodeOtherPssKb` | {'int': 7187} |
| `cookiePersistPssKb` | {'int': 7187} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7187} |
| `execDaemonWindowProcesses` | {'int': 7187} |
| `execDaemonWindowPssKb` | {'int': 7187} |
| `kind` | {'str': 7187} |
| `playwrightServerPssKb` | {'int': 7187} |
| `playwrightWorkerPssKb` | {'int': 7187} |
| `sandHostPssKb` | {'int': 7187} |
| `sessionSyncPssKb` | {'int': 7187} |
| `supervisorPssKb` | {'int': 7187} |
| `uaGovernorPssKb` | {'int': 7187} |
| `unrecognizedNodeProcesses` | {'int': 7187} |
| `unrecognizedNodePssKb` | {'int': 7187} |
| `webBotAuthPssKb` | {'int': 7187} |
| `windowRouterPssKb` | {'int': 7187} |
| `xfcePanelPssKb` | {'int': 7187} |
| `xvfbPssKb` | {'int': 7187} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1588} |
| `kind` | {'str': 1588} |
| `source` | {'str': 1588} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7187 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
