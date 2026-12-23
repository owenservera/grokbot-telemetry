# sandbox_telemetry_parse — 2026-12-23 02:23:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8111637 lines=17604
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7912 |
| `process_role_sample` | 7912 |
| `store_fuse_start` | 1768 |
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
| `chromeBrowserPssKb` | {'int': 7912} |
| `chromeGpuPssKb` | {'int': 7912} |
| `chromeOtherPssKb` | {'int': 7912} |
| `chromeProcesses` | {'int': 7912} |
| `chromeProfiles` | {'int': 7912} |
| `chromeRendererMaxPssKb` | {'int': 7912} |
| `chromeRendererPssKb` | {'int': 7912} |
| `chromeRenderers` | {'int': 7912} |
| `chromeTabs` | {'int': 7912} |
| `chromeTabsProbedProfiles` | {'int': 7912} |
| `chromeUtilityPssKb` | {'int': 7912} |
| `desktopPssKb` | {'int': 7912} |
| `hostPssKb` | {'int': 7912} |
| `kind` | {'str': 7912} |
| `memAvailableKb` | {'int': 7912} |
| `memTotalKb` | {'int': 7912} |
| `otherPssKb` | {'int': 7912} |
| `processes` | {'int': 7912} |
| `pssFallbackProcesses` | {'int': 7912} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7912} |
| `boundedLogPssKb` | {'int': 7912} |
| `boxNodeOtherPssKb` | {'int': 7912} |
| `cookiePersistPssKb` | {'int': 7912} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7912} |
| `execDaemonWindowProcesses` | {'int': 7912} |
| `execDaemonWindowPssKb` | {'int': 7912} |
| `kind` | {'str': 7912} |
| `playwrightServerPssKb` | {'int': 7912} |
| `playwrightWorkerPssKb` | {'int': 7912} |
| `sandHostPssKb` | {'int': 7912} |
| `sessionSyncPssKb` | {'int': 7912} |
| `supervisorPssKb` | {'int': 7912} |
| `uaGovernorPssKb` | {'int': 7912} |
| `unrecognizedNodeProcesses` | {'int': 7912} |
| `unrecognizedNodePssKb` | {'int': 7912} |
| `webBotAuthPssKb` | {'int': 7912} |
| `windowRouterPssKb` | {'int': 7912} |
| `xfcePanelPssKb` | {'int': 7912} |
| `xvfbPssKb` | {'int': 7912} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1768} |
| `kind` | {'str': 1768} |
| `source` | {'str': 1768} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7912 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
