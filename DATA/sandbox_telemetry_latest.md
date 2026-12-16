# sandbox_telemetry_parse — 2026-12-16 03:24:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3235988 lines=7084
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3155 |
| `process_role_sample` | 3155 |
| `store_fuse_start` | 764 |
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
| `chromeBrowserPssKb` | {'int': 3155} |
| `chromeGpuPssKb` | {'int': 3155} |
| `chromeOtherPssKb` | {'int': 3155} |
| `chromeProcesses` | {'int': 3155} |
| `chromeProfiles` | {'int': 3155} |
| `chromeRendererMaxPssKb` | {'int': 3155} |
| `chromeRendererPssKb` | {'int': 3155} |
| `chromeRenderers` | {'int': 3155} |
| `chromeTabs` | {'int': 3155} |
| `chromeTabsProbedProfiles` | {'int': 3155} |
| `chromeUtilityPssKb` | {'int': 3155} |
| `desktopPssKb` | {'int': 3155} |
| `hostPssKb` | {'int': 3155} |
| `kind` | {'str': 3155} |
| `memAvailableKb` | {'int': 3155} |
| `memTotalKb` | {'int': 3155} |
| `otherPssKb` | {'int': 3155} |
| `processes` | {'int': 3155} |
| `pssFallbackProcesses` | {'int': 3155} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3155} |
| `boundedLogPssKb` | {'int': 3155} |
| `boxNodeOtherPssKb` | {'int': 3155} |
| `cookiePersistPssKb` | {'int': 3155} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3155} |
| `execDaemonWindowProcesses` | {'int': 3155} |
| `execDaemonWindowPssKb` | {'int': 3155} |
| `kind` | {'str': 3155} |
| `playwrightServerPssKb` | {'int': 3155} |
| `playwrightWorkerPssKb` | {'int': 3155} |
| `sandHostPssKb` | {'int': 3155} |
| `sessionSyncPssKb` | {'int': 3155} |
| `supervisorPssKb` | {'int': 3155} |
| `uaGovernorPssKb` | {'int': 3155} |
| `unrecognizedNodeProcesses` | {'int': 3155} |
| `unrecognizedNodePssKb` | {'int': 3155} |
| `webBotAuthPssKb` | {'int': 3155} |
| `windowRouterPssKb` | {'int': 3155} |
| `xfcePanelPssKb` | {'int': 3155} |
| `xvfbPssKb` | {'int': 3155} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 764} |
| `kind` | {'str': 764} |
| `source` | {'str': 764} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3155 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
