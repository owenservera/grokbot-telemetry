# sandbox_telemetry_parse — 2026-12-17 02:36:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4278836 lines=9309
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4172 |
| `process_role_sample` | 4172 |
| `store_fuse_start` | 955 |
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
| `chromeBrowserPssKb` | {'int': 4172} |
| `chromeGpuPssKb` | {'int': 4172} |
| `chromeOtherPssKb` | {'int': 4172} |
| `chromeProcesses` | {'int': 4172} |
| `chromeProfiles` | {'int': 4172} |
| `chromeRendererMaxPssKb` | {'int': 4172} |
| `chromeRendererPssKb` | {'int': 4172} |
| `chromeRenderers` | {'int': 4172} |
| `chromeTabs` | {'int': 4172} |
| `chromeTabsProbedProfiles` | {'int': 4172} |
| `chromeUtilityPssKb` | {'int': 4172} |
| `desktopPssKb` | {'int': 4172} |
| `hostPssKb` | {'int': 4172} |
| `kind` | {'str': 4172} |
| `memAvailableKb` | {'int': 4172} |
| `memTotalKb` | {'int': 4172} |
| `otherPssKb` | {'int': 4172} |
| `processes` | {'int': 4172} |
| `pssFallbackProcesses` | {'int': 4172} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4172} |
| `boundedLogPssKb` | {'int': 4172} |
| `boxNodeOtherPssKb` | {'int': 4172} |
| `cookiePersistPssKb` | {'int': 4172} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4172} |
| `execDaemonWindowProcesses` | {'int': 4172} |
| `execDaemonWindowPssKb` | {'int': 4172} |
| `kind` | {'str': 4172} |
| `playwrightServerPssKb` | {'int': 4172} |
| `playwrightWorkerPssKb` | {'int': 4172} |
| `sandHostPssKb` | {'int': 4172} |
| `sessionSyncPssKb` | {'int': 4172} |
| `supervisorPssKb` | {'int': 4172} |
| `uaGovernorPssKb` | {'int': 4172} |
| `unrecognizedNodeProcesses` | {'int': 4172} |
| `unrecognizedNodePssKb` | {'int': 4172} |
| `webBotAuthPssKb` | {'int': 4172} |
| `windowRouterPssKb` | {'int': 4172} |
| `xfcePanelPssKb` | {'int': 4172} |
| `xvfbPssKb` | {'int': 4172} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 955} |
| `kind` | {'str': 955} |
| `source` | {'str': 955} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4172 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
